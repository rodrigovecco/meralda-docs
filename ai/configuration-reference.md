# Configuration: cfg.ini, cfg/*.php and Per-Language Overrides

> Where each setting lives, who reads it, and which "obvious" keys do nothing. Verified
> against `src/mwap/modules/mw/ap/apabs.php`, `data/cfg`, `ui/main` and `src/app`.

## The two INI sources

`mwmod_mw_ap_apabs::create_cfg()` (`ap/apabs.php:137`) merges exactly two files:

```php
new mwmod_mw_data_cfg_src_ini("def", system_path . "/cfg.ini"),   // src/mwap/cfg.ini
new mwmod_mw_data_cfg_src_ini("cus", instance_path . "/cfg.ini"), // src/app/cfg.ini
```

Sources are loaded in order and `add_value()` overwrites `value` each time, so the
**instance file wins** and `def` stays available as `default_value`
(`data/cfg/item.php:88`). Values are parsed with `parse_ini_file()`
(`data/cfg/src/ini.php`): they arrive as strings and INI treats `true/on/yes` as
`"1"`.

Read with:

```php
$ap->get_cfg()->get_value("timezone");
$ap->get_cfg()->get_value_boolean("register_lng_msg");   // true/yes/enabled/ok/y/1
$ap->get_cfg()->get_value_as_list_no_blank("upload_allowed_extensions");
$ap->get_cfg()->is_on_list("debug_ips", $_SERVER["REMOTE_ADDR"]);
```

Boolean parsing is defined in `data/cfg/item.php:load_boolean_value()`; anything
not in that list is false, including the string `"no"`.

## Keys the core actually reads

| Key | Read in | Effect |
|---|---|---|
| `timezone` | `ap/apabs.php:87` `after_init()`, and again for cron jobs | `date_default_timezone_set()` |
| `adminui` | `ap/apabs.php:99` `load_admin_ui()` | code of the admin submanager (default in `mwap/cfg.ini`: `uiadmin`) |
| `upload_allowed_extensions` | `helper/fileman.php:19` | comma list of allowed upload extensions |
| `register_lng_msg` | `ap/def.php:36` `on_shutdown()` | writes missing language strings back to `lngmsgs` |
| `register_permissions_requests` | `users/usersman.php:15` | logs permission checks to the debug UI |
| `debug_restrict_ips` | `users/permissions/special/debug.php:16`, `experimental.php:95` | restricts the special `debug` permission to listed IPs |
| `debug_ips` | same files | comma list used with the above |
| `site_name` | `ui2/template/main.php:73` | footer copyright only |

`page_title` and `country` / `main_currency` in `cfg.ini` are **not read by the
core**. They are available to project code through `get_value()`, nothing more. The
page `<title>` comes from the per-language file below.

## Per-language config (the source of the page title)

`app/cfg/lng/<code>/cfg.php` returns an array that `mwmod_mw_lng_lngitem` loads
(`lng/lngitem.php`, `get_init_cfg_data()`):

```php
<?php
$data = array(
    "pagetitle" => "Palpung Lima",
    "sitename"  => "Palpung Lima",
);
```

- `get_page_title()` reads `pagetitle` (`ui/main/uimainabs.php:447`); with no
  language loaded it returns the literal `ADMIN`.
- User mailers and notifications read `sitename` (`users/usermailer.php:153`,
  `mail/notification/notificationabs.php:250`).

Language INI files live separately: `lng/cfg/<code>.ini` in the instance, merged
over the system one, and they drive locale/globalize/DevExtreme message files
(`lng/lngitem.php::create_inicfg()`). See `ai/i18n-and-interface-texts.md`.

## PHP config files in `src/app/cfg/`

These are included by the framework and **must leave their result in a variable
named exactly as the framework expects**.

| File | Included from | Contract |
|---|---|---|
| `cfg/db.php` | `ap/apabs.php:574` `connect_db()` | `$data` array: `host`, `db`, `user`, `pass`, `port` |
| `cfg/sysmail.php` | `mail/mailer/man/system.php:7` | `$data` array with `auth.*`, `header.*`, `replyto.*` (see mail doc) |
| `cfg/sysmail/setupphpmailer.php` | `mail/mailer/man/system.php` | optional, receives `$phpmailer` to tweak |
| `cfg/install.php` | `ui/install/installmain.php:112` | `$data` with `allowed`, `allowed_ips`, `pass`, `setupmainuser` |
| `managers/user.php` | `ap/apbase.php::create_submanagerbydefmethod()` | must set `$subman` |

Both PHP config loaders wrap the `include` in `ob_start()`/`ob_end_clean()`, so a
stray `echo` is swallowed; a parse error is not.

## JSON config (available, unused by core)

`$ap->jsonCfgMan` is a `mwmod_mw_data_json_mancuspath` rooted at
`src/app/cfg/json` (`ap/apabs.php:53`). No core class consumes it today; it exists
for project code that prefers JSON over PHP arrays.

## Things that look like config but are not

- `debug_mode` in `cfg.ini` does not enable error display. Error display is a PHP
  setting; the `debug_mode` flag you will find in `ui/sub/uiabs.php` is a per-UI
  property, unrelated to the INI key.
- There is no core "environment" switch; production vs development is decided by
  PHP ini, web server config and whether debug subinterfaces are exposed.
- `upload_allowed_extensions` is a whitelist, but `fileman` also enforces a hard
  blacklist (`php`, `phtml`, `pl`, `py`, `sh`, `htaccess`, ...) that cannot be
  widened from config.

## Rules for agents

1. Put project settings in `src/app/cfg.ini`; never edit `src/mwap/cfg.ini`
   (shared submodule).
2. Do not document or rely on `page_title` in `cfg.ini`. To change the browser
   title, edit `src/app/cfg/lng/<code>/cfg.php` under `pagetitle`.
3. When you add a PHP config file, follow the existing contract: same folder, same
   variable name, no output.
4. Read booleans with `get_value_boolean()`, lists with
   `get_value_as_list_no_blank()`; do not compare raw strings from `get_value()`.
5. Anything security-relevant must fail closed: a missing or malformed key must not
   widen access.
