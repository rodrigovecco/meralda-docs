# Framework Bootstrap and Entry Points

> What happens from the moment the web server receives a request until project code
> runs. Verified against `src/mwap` and `src/public_html` in the Meralda
> repository (core 26.0.0). The code wins over this text.

## 1. Base paths

`mwmod_mw_ap_apabs` computes five paths at boot (`src/mwap/modules/mw/ap/apabs.php`,
`get_path()` around line 868):

| Code | Meaning | In this repository |
|---|---|---|
| `system` | core root | `src/mwap` |
| `instance` | project config and content | `src/app` |
| `root` | one level above `system` | `src` |
| `public` | document root | `src/public_html` |
| `userfiles` | private data written by the app | `src/appdata` |
| `userfilespublic` | public data served by the web server | `src/public_html/data` |

The folder names behind `userfiles` can be changed with
`set_userfiles_sub_path($priv, $public)` (`ap/apabs.php`, around line 947); the
defaults are `appdata` and `data`.

Use `$ap->get_path("userfiles")` or, for subfolders, `$ap->get_sub_path("files",
"userfiles")`. `get_sub_path()` rejects `..`, backslashes, null bytes and Unicode
slashes; never build a path by concatenating request data.

## 2. Boot chain

Every web entry point does the same:

```
public_html/<entry>/index.php or service.php
  └─ public_html/init.php                 (src/public_html/init.php:2)
       └─ src/app/init.php                (project configuration)
            ├─ src/mwap/preinit.php       (autoloader + base classes)
            ├─ register project modules and theme
            ├─ define class mw_app extends <project ap>
            ├─ new mw_app() + set_instance_path(src/app)
            ├─ src/mwap/afterinit.php     (root_path, system_path, after_init)
            ├─ connect_db() → after_connect_db_ok() / after_connect_db_fail()
            └─ register_shutdown_function(mw_shutdown)
       └─ set_public_path(public_html)
```

Exact anchors:

- `src/public_html/init.php` includes `app/init.php`, then calls
  `set_public_path()`.
- `src/app/init.php` includes `mwap/preinit.php`, registers the project prefixes,
  defines `class mw_app` and stores the singleton in
  `$GLOBALS["__mw_main_ap"]`.
- `src/mwap/preinit.php` creates `$GLOBALS["__mw_autoload_manager"]` and registers
  three sub-prefixes: `mw` under parent `mwmod` (`modules/mw`), `cus` under
  `mwcus`, and `common` under `mwcommon` (`modules/mwcommon`). It then calls
  `spl_autoload_register('__autoloadMW')`.
- `src/mwap/afterinit.php` sets `root_path`, `system_path` and calls
  `after_init()`, which applies the configured `timezone` (`ap/apabs.php:87`).

If `connect_db()` fails, `after_connect_db_fail()` redirects to
`$ap->outofserviceURL` (default `/outofservice`) and exits (`ap/apabs.php:541`).
There is no styled error page when the database is down.

## 3. Real entry points

| Entry point | Used by | What it does |
|---|---|---|
| `/admin` | admin panel | `session_start`, validates user, runs the subinterface, outputs HTML |
| `/get/...` | AJAX and UI commands | rewrites to `/appcmd/dosubmancmd.php` |
| `/appcmd/dosubmancmd.php` | internal target of `/get` | `exec_submancmd_and_user_validation()` |
| `/service/<module>/` | APIs | `service.php` builds the service and calls `execServiceByREQUEST_URI()` |
| `/cronjobs/<man>/<job>.php` | system cron | `cronjobinit.php` + `mw_exec_cron_job_on_file(__FILE__)` |
| `/install` | initial install | `uiinstall` UI, guarded by `app/cfg/install.php` |
| `/recibo.php` | public token page | standalone pattern: include `app/init.php` and validate a row token |
| `/outofservice` | maintenance | static HTML |

`/admin/index.php` calls `session_start()`, `ob_start()`, includes `init.php`,
gets `get_submanager("uiadmin")`, then runs `exec_user_validation()`,
`exec_sub_interface()` and `exec_full_output()`. `/admin/logout.php` calls
`exec_user_logout()`. The output buffer matters: the framework flushes buffers and
sends headers.

`/admin/index.php` uses `exec_user_validation()`, not
`exec_login_and_user_validation()`: login is a subinterface shown when there is no
session.

## 4. How `/get` resolves

`src/public_html/get/.htaccess`:

```apache
RewriteRule  (.*) /appcmd/dosubmancmd.php
```

The rule has **no** `[QSA]` and does not capture the query string: parameters
travel in the path, not in `?a=b`.

`exec_submancmd_with_options()` (`ap/apabs.php:337`):

1. Parses `REQUEST_URI` and finds the base returned by
   `get_submanagerexeccmdurl()`, which is `"/get"` (`ap/apabs.php:463`).
2. Splits the rest on `/`: first segment is the submanager code, second is the
   command. Both are validated with `check_str_key_alnum_underscore()`.
3. `get_submanager($mancod)` must return an object and
   `__accepts_exec_cmd_by_url()` must be true.
4. The method is `exec_getcmd_<command>`. If it does not exist, the request dies.
5. Remaining segments are read as key/value pairs. With an odd count, the last one
   is the `filename`. If the manager implements `getExecCmdParamsBreakCode()`,
   everything from that code onward is the filename.
6. When validation is enabled, `exec_user_validation()` runs **after** parsing, and
   `checkGetCmdOmitValidateUser($cmdcod, $params, $filename)` can exempt a command.
   This is the only public-command hook on this path.

Example:

```
/get/admin/sxml/ui/usuarios/itemid/12/saveitem.xml
     man   cmd  k    v       k    v    filename
```

`ui` is just another parameter: the main UI interprets it to pick a subinterface
(hyphen-separated). The generic router knows nothing about `ui`.

## 5. Services

`src/public_html/service/hello/service.php`:

```php
include "init.php";
$service = new mwmod_mw_service_hello_hello("service/hello");
$service->execServiceByREQUEST_URI();
```

Each service folder is a module with an `.htaccess` that rewrites everything to its
`service.php`. The root service implements `createChildByMethod_<cod>()`; children
resolve by path. Full detail: `ai/service-layer-and-api-tokens.md`.

## 6. Cron jobs

`src/public_html/cronjobs/cronjobinit.php`:

```php
function mw_exec_cron_job_on_file($file){
    $mancod = basename(dirname($file));
    $jobcod = substr(basename($file), 0, strripos(basename($file), "."));
    $ap = mw_get_main_ap();
    return $ap->get_submanager("jobs")->exec_job_as_cron($mancod, $jobcod);
}
```

The **file path is the job identity**. `/cronjobs/mails/sendnext.php` runs job
`sendnext` of submanager `mails`. See `ai/cronjobs-and-jobs.md`.

## 7. Install and IP restriction

`app/managers/uiinstall.php` is the install UI. `app/cfg/install.php` returns an
array with `allowed`, `allowed_ips` (defaults `::1` and `127.0.0.1`) and the
`pass` / `setupmainuser` keys. `/install` is not public: when `allowed` is false
or the IP is not listed, it must not let you in.

## 8. Typical boot failures

- **Class not found**: the name prefix does not match the folder registered in
  `app/init.php`. The autoloader maps `_` to `/`.
- **Everything redirects to /outofservice**: the database connection fails. Check
  `app/cfg/db.php`; the real error is in the PHP log, not on the page.
- **404 on `/get/...`**: Apache without `mod_rewrite`, `AllowOverride None`, or
  Nginx without the equivalent rule. See `ngix/nginx-meralda-includes.conf`.
- **Only the first request works**: a new entry point forgot `session_start()`;
  sessions do not start by themselves.

## Rules for agents

1. A new entry point copies `admin/index.php`: `session_start`, `ob_start`,
   include `init.php`, resolve the UI, validate, execute, output.
2. Do not add logic to `public_html/init.php` or `preinit.php`; configure the
   project in `src/app/init.php`.
3. For a new HTTP endpoint choose, in order: service (`/service/...`), UI command
   (`/get/...`), and only then a standalone script with a token.
4. Never trust the path for filesystem access without `get_sub_path()`.
5. If you touch `.htaccess`, update the Nginx equivalent in `ngix/`: both
   deployments exist.
