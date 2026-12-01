# Deployment: Apache, Nginx and Runtime Settings

> A process guide for putting a Meralda site online: document root, rewrite rules,
> writable paths, sessions and the traps that only appear in production. Based on
> the shipped `.htaccess` files, `ngix/` configs and the checks in
> `util/phphealth.php`.

## 1. Document root

The document root is **`src/public_html`**, never the repository root and never
`src/`.

```
/var/www/site/src/public_html    ← DocumentRoot
/var/www/site/src/app            ← config + content (not reachable)
/var/www/site/src/mwap           ← framework (not reachable)
/var/www/site/src/appdata        ← private data (not reachable)
/var/www/site/src/mwaplogs       ← cron log (not reachable)
```

If `src/app` or `src/mwap` are reachable over HTTP, stop and fix the vhost before
anything else: `app/cfg/db.php` and `app/cfg/sysmail.php` contain credentials.

`public_html/index.php` is a stub that redirects to `/admin`. `/outofservice`
must exist because `after_connect_db_fail()` redirects there.

## 2. Apache

Required: `mod_rewrite`, `AllowOverride All` (or at least `FileInfo`) on
`public_html`, and `mod_headers` if you forward bearer tokens.

Rules that must be active:

| Path | File | Effect |
|---|---|---|
| `/get/` | `get/.htaccess` | rewrite everything to `/appcmd/dosubmancmd.php` |
| `/service/<name>/` | `service/<name>/.htaccess` | rewrite to that module's `service.php` |
| `/cronjobs/` | `cronjobs/.htaccess` | deny all except `::1` |
| `/uploads/<app>/` | project `.htaccess` | deny PHP execution, no indexes |

Forward the Authorization header, which FastCGI/Apache drops by default:

```apache
RewriteEngine On
RewriteCond %{HTTP:Authorization} .
RewriteRule .* - [E=HTTP_AUTHORIZATION:%{HTTP:Authorization}]
```

This matters for `/service/*` with `Authorization: Bearer ...`; see
`ai/mcp-claude-connector-troubleshooting.md` for the full failure mode.

### The trailing-slash trap on services

`POST /service/<name>` (no slash) gets a 301 from `mod_dir` to
`/service/<name>/`. Most clients resend a 301 as GET, so the API call arrives as
the wrong method. Either callers always use the trailing slash, or add a rule that
routes the extensionless path directly to `service.php` (the pattern used by the
MCP setup: "if it is a real directory with a service.php, serve it without a
redirect").

## 3. Nginx

Nginx ignores `.htaccess`. Equivalent configuration for the shipped rules:

```nginx
root /var/www/site/src/public_html;
index index.php;

# /get/ gateway
location /get/ {
    rewrite ^/get/(.*)$ /appcmd/dosubmancmd.php last;
}

# One block per service module
location /service/aportes/ {
    try_files $uri $uri/ /service/aportes/service.php?$args;
}

# Cron files are not for the web
location /cronjobs/ {
    allow 127.0.0.1;
    allow ::1;
    deny all;
}

# Public upload folder: no code execution
location /uploads/ {
    location ~* \.(php|phtml|phar|cgi|pl)$ { deny all; }
    autoindex off;
}

location ~ \.php$ {
    include fastcgi_params;
    fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
    fastcgi_param HTTP_AUTHORIZATION $http_authorization;
    fastcgi_pass unix:/run/php/php-fpm.sock;
}
```

The repo ships `ngix/example.conf` and `ngix/nginx-meralda-includes.conf`; the
latter only covers the modules that existed when it was written (`get`,
`cronjobs`, `service/hello`, kcfinder). Add a service block for every new module.

## 4. PHP requirements and settings

- PHP 8 with `mysqli`, `json` and `mbstring`; typed properties in `users2` and
  `ui2` mean PHP 7.4 is the floor, and 8.x is what the current code targets.
  PHPMailer ships in `modulesext`.
- Sessions, as audited by `util/phphealth.php`:

```ini
session.use_strict_mode = 1
session.use_only_cookies = 1
session.cookie_httponly = 1
session.cookie_secure = 1
session.cookie_samesite = Lax
session.cookie_lifetime = 0
session.use_trans_sid = 0
```

- Uploads: `upload_max_filesize` and `post_max_size` are the real limits;
  `fileman` only reports them.
- `display_errors` off in production, `log_errors` on. The framework's own
  `debug_mode` flag is per-UI, not a PHP switch.

## 5. Writable paths

The web user needs write access to:

```
src/appdata/            (private user files, tree data, queue content)
src/mwaplogs/           (cronjobs.csv)
src/app/cfg/            only if the app edits config from the UI
```

Everything under `src/mwap` and `src/public_html/res` should be read-only for the
web user. `register_lng_msg` writes into `src/mwap/lngmsgs`; if the core is
read-only (as it should be), leave that flag off in production.

## 6. HTTPS and absolute URLs

`getURLabs()` (`ap/apabs.php:57`) chooses `https://` only when
`$_SERVER['HTTPS']` is set. Behind a TLS-terminating proxy that variable is often
empty, so the app builds `http://` links and the browser blocks or downgrades them.
Set `HTTPS=on` (or the equivalent FastCGI param) at the proxy.

## 7. First deploy checklist

1. Document root = `src/public_html`; `app`/`mwap`/`appdata` not reachable.
2. `app/cfg/db.php` and `app/cfg/sysmail.php` filled in, permissions 640.
3. Migrations applied (`ai/../agents/db-migrations.md`).
4. `/admin` loads, login works, a datagrid loads data.
5. `/get/admin/sxml/...` returns XML, not 404.
6. Cron job runs from CLI and writes `mwaplogs/cronjobs.csv`.
7. Sessions secure per the ini above; HTTPS links are https.
8. `/install` disabled (`app/cfg/install.php: allowed => false`).

## Rules for agents

1. Never "fix" a 404 by moving the document root up one level; expose only
   `public_html`.
2. When you change a `.htaccess`, update the Nginx equivalent in the same change.
3. Prefer PHP CLI cron over HTTP cron; the `.htaccess` denies the web path on
   purpose.
4. After deploy, verify with a real request: login, one AJAX call, one service call,
   one cron run. A page that renders is not proof.
5. Do not enable `register_lng_msg` on a read-only core; collect strings in
   development instead.
