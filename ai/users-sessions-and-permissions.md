# Users, Roles, Permissions and Sessions

> How authentication actually works in Meralda: what is stored in the session, how the
> login token and the IP check work, how roles become permissions, and which gate the
> admin UI really asks for. Verified against `src/mwap/modules/mw/users`,
> `users2`, `ui` and `service`.

## Two user stacks

| Stack | Base classes | Status |
|---|---|---|
| `users` | `mwmod_mw_users_def_usersman`, `mwmod_mw_users_usersman` | legacy, still used by some projects |
| `users2` | `mwmod_mw_users2_def_usersman` → `mwmod_mw_users2_usersmanabs` | current; adds typed helpers, stricter defaults, forced password change |

`users2` is opt-in: a project gets it by extending `mwmod_mw_ap_def2`
(`src/mwap/modules/mw/ap/def2.php`), whose `create_submanager_user()` builds the
full stack and declares roles and permissions. `mwmod_mw_ap_def` declares no
catalog inline; its inherited `create_user_manager()` resolves the `user`
submanager, which falls back to `app/managers/user.php`.

`mwmod_mw_users2_usersmanabs::applyDefaultSecuritySettings()`
(`users2/usersmanabs.php:31`) enables the login session token and a login lock
after 3 failed attempts, for 10 seconds (`set_disable_login_after_fail(true, 10, 3)`
— the arguments are enabled, seconds, tries). It is called from the constructor, so
an override that does not call `parent::__construct()` silently loses both.

## Session contents and validation

On login, `set_current_session_var()` (`users/base/usersmanabs.php:1307`) writes
three keys into `$_SESSION[$sessionvar]` (default `__current_user_data`):

| Key | Value |
|---|---|
| `id` | user id |
| `token` | random 20-char string, also set as a cookie |
| `ip` | `$_SERVER['REMOTE_ADDR']` at login time |

The cookie name is `<sessionvar>_token` (so `__current_user_data_token`), set with
`setcookie(..., time() + 86400 * 30, "/")` (`usersmanabs.php:1291`). It is a
cookie/session binding, not a bearer token: it lives 30 days while the PHP session
may die earlier.

`exec_user_validation()` (`usersmanabs.php:859`) rejects the request when:

1. the session has no `id`, or the user does not exist;
2. the session has a `token` and the cookie is missing or different;
3. the session `ip` differs from the current `REMOTE_ADDR` (unless
   `$disableUserIPsessionValidations` is set on the manager).

Consequences worth knowing:

- A user behind a rotating IP (mobile network, load balancer without sticky
  sessions) is logged out. Fix the proxy, not the check.
- `session_destroy()` happens only on the logout entry point
  (`ui/main/uimainabs.php:118`); the cookie is left behind but stops matching.
- Any new entry point must call `session_start()` before the framework, or
  validation silently sees an empty session.

## Login flow

`login($username, $pass)` (`usersmanabs.php:906`): look up by identifier name,
`check_login_pass()`, `can_login()`, then `login_user()`. `login_user()` either
stores the session (web) or only sets the in-memory user when
`ServiceMode` is on (services), in which case **no session is touched**.

The login form carries a hidden `login_token` input
(`uitemplates/sbadmin/sub/uilogin.php:280`, `ui2/sub/uilogin.php:325`). The value
is fetched with the `dl_logintoken` command (it returns the session token as the
`chiwawa` property; `ui2/sub/uilogin.php:75`) and injected into the field by the
login JS. On submit, `login_session_token_check()` (`usersmanabs.php:1028`)
compares it with `get_login_session_token()`. This is the only CSRF
token in the framework; there is no per-form token for admin actions. CSRF
protection for those relies on the session cookie attributes, which the PHP health
check audits (`util/phphealth.php` around line 1020: `use_strict_mode`,
`use_only_cookies`, `cookie_httponly`, `cookie_secure`, `cookie_samesite` in
lax/strict).

## Brute-force protection

Two independent mechanisms:

1. **Per-session throttle** — `set_disable_login_after_fail($enabled, $seconds, $tries)`
   counts failures in the login security session key and blocks further attempts
   for `$seconds`. It is per browser session, so it does not stop a script that
   drops cookies.
2. **Per-IP activity table** — `mainap->get_submanager("bruteforce")`
   (`bruteforce/man.php`) records `failed_attempts` per IP, locks for 5 minutes
   after 4 failures and exposes `getCurrentIPBlacklistItem()`. The login handler
   calls it (`usersmanabs.php:1196-1240`); the tables come from migration
   `000002_bruteforce_tables.sql`.

The bruteforce manager reads `REMOTE_ADDR` directly; behind a reverse proxy every
request looks like the proxy IP unless the deployment rewrites it.

## Roles and permissions

A **role** (`users/rols/rol.php`) is:
- a code and a display name;
- a column in the users table (`get_tbl_field_name()`), a `tinyint(1)` flag that
  `fix_tbl_fields()` adds automatically if missing;
- a set of permissions.

A **permission** (`users/permissions/permission.php`) declares which role codes
grant it and can:
- `set_catch_all_requests(true)` — `$user->allow($code)` is answered by the
  permission itself instead of by the user object;
- add parent permissions (any one of them allows);
- always allow the main user (`allways_allow_main_user`, default true).

Canonical catalog: `mwmod_mw_ap_def2::create_submanager_user()` declares roles
`public`, `all`, `user`, `admin` and permissions `view`, `editmydata`,
`adminusers`, `admin`, `mainadmin`, `owntoken`, plus the special `debug`
(which itself honours `debug_restrict_ips` / `debug_ips`). A project may copy this
into `app/managers/user.php`, where the file must end by assigning the manager to
`$subman` (`create_submanagerbydefmethod()` includes that file and returns
`$subman`).

### The gate the admin UI actually asks for

`admin_user_ok()` in every admin UI class returns
`$user->allow("admininterfase")` (`ui/main/uimainabs.php:970`,
`ui/def/main/admin.php:23`, `ui2/def/main/admin.php:30`). That code is **not** in
the default catalog. Consequence verified in code: the AJAX gate
(`ui/main/uimainabsajax.php`, `sxml_cmd_ok()` / `dl_cmd_ok()`) and
`exec_getcmd_json()` pass only for the main user (id 1 and `is_main`), because
`allow()` falls back to `is_main()` when the permission item does not exist.

If a project needs non-main administrators to use AJAX, declare the permission:

```php
$permissionsman->add_item(new mwmod_mw_users_permissions_permission(
    "admininterfase", "Acceder a la interfaz de administración", "admin", $permissionsman));
```

Page loads are a separate decision: each subinterface decides with
`is_allowed()` and its own `allow()` call, so a broken `admininterfase` shows up
as "the page renders but every grid/bulk action answers not allowed".

### Programmatic checks

- `$user->allow($code, $params)` — the single entry point.
- `$user->hasPermission($codes, $params)` (users2) — true if any of the codes is
  allowed; `hasAllPermissions()` requires all.
- Managers and items usually expose `allow_admin()`, `allow_cfg()`,
  `allowDelete()`, `allowUpdate()`; override the item-level ones for per-row rules.
- `$mainap->current_admin_user_allow($code)` and `current_user_allow($code)`
  are shortcuts that use the admin / regular user managers.

## Tokens: three different things

| Credential | Created by | Validated by | Notes |
|---|---|---|---|
| Session cookie token | `create_token_cookie()` | `exec_user_validation()` | binds cookie to session |
| API token (JWT `type=apitoken`) | `users/apitoken/man.php::createToken()` | `findActiveByJwt()` | random bytes hashed in DB; JWT is the bearer; scope is mandatory |
| Password-base JWT | `users/jwt/man.php` via `setPswBaseTokenSession()` | service `$authPwdBaseToken` | full user permissions; embeds `sha256(password hash)`, so a password change invalidates it; `neverExpires` is true by default |

API tokens cannot be created without a non-empty permission list, and every code is
checked against the declared catalog (`users/apitoken/man.php`, `createToken()`).
The service layer intersects user permissions with the token scope; see
`ai/service-layer-and-api-tokens.md`.

## Passwords

`users/passpolicy.php` holds the policy. The legacy default in
`users/def/usersman.php::create_pass_policy()` allows changing the password from
the "remember login" UI and does not require upper/lower/number classes. users2
adds `mustChangePassword()` and the forced-change subinterface
(`ui2/main.php::getForcedSecuritySubinterfaceCode()`), which replaces any
subinterface not marked `isAllowedDuringForcedSecurityAction()`.

## Rules for agents

1. Never add a new authentication mechanism. Extend the user manager, roles and
   permissions; services and UI already consume them.
2. When you create a project user manager, declare **all** permission codes the UI
   checks, including `admininterfase`, and end `app/managers/user.php` with
   `$subman = ...`.
3. Do not bypass `exec_user_validation()` in a new entry point. If a command must
   be public, use `checkGetCmdOmitValidateUser()` on the manager, or a service
   root, and document why.
4. Treat `admin_user_ok()` as an AJAX gate, not as page authorization. Authorize
   per subinterface and per item.
5. Changing a user's password must invalidate outstanding password-base tokens; do
   not issue long-lived JWTs from ad-hoc code.
6. The IP check is part of the session contract: do not disable
   `disableUserIPsessionValidations` to "fix" logouts behind a proxy.
