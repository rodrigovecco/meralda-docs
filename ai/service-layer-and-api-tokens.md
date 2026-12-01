# Service Layer and Token Authentication

> This document covers the HTTP service layer that was previously undocumented: how to expose
> authenticated endpoints without inventing a custom token scheme. Read it before building an API.

## What it gives you

Meralda ships a service layer under `public_html/service/` with a route hierarchy, token
authentication, configurable failure codes and access to the client IP. There is no need to
create custom token tables or hand-rolled validations.

## Entry point and hierarchy

```
src/public_html/service/
    <module>/service.php        ← module root
    <module>/init.php           ← bootstrap
src/mwap/modules/mw/service/
    abs.php                     ← mwmod_mw_service_abs (shared base)
    base.php                    ← mwmod_mw_service_base (children, isAllowed)
    user/root.php               ← root with user authentication
    whoami/root.php             ← minimal example
    test/test.php               ← example with children
```

Every service extends `mwmod_mw_service_base`. Children are created with
`createChildByMethod_<cod>()` or `createChildByNum()`, and `autocreateChildrenCods`
declares them in bulk.

## Authentication

`mwmod_mw_service_user_root` provides two modes, enabled through public flags:

| Flag | What it validates | Permissions |
|---|---|---|
| `$authApiToken = true` | JWT `type=apitoken` issued by the core and checked against the token table | Intersection of the user's permissions and the token's declared scope |
| `$authPwdBaseToken = true` | JWT bound to the user's password | Full permissions of the user |

Tokens arrive as Bearer (`getRequestTokenBearer()`). Service login goes through
`login_user_api_token_mode()` or `login_user_service_mode()`; from there `allow()` behaves
exactly as it does in the admin UI.

## Failure responses

```php
$this->authFailUnauthenticated();   // 401
$this->authFailForbidden();         // 403
$this->authFailNotFound();          // 404, stealth mode for scanners and fail2ban
$this->authFailSilent = true;       // no response body
```

## IP restriction

`mwmod_mw_service_abs::getRequestIP()` returns the client IP. The supported way to restrict
access is to override `isAllowed()` in the service:

```php
public $allowedIps = array("100.123.150.92");

function isAllowed(){
    if(!in_array($this->getRequestIP(), $this->allowedIps, true)){
        return false;
    }
    return parent::isAllowed();
}
```

## Request body

- `$this->JsonRequestBodyData` exposes the received JSON as a `mwmod_mw_data_var_man`.
- `$this->JsonPostKey` (default `json_data`) allows the JSON payload inside a POST field.

## Minimal skeleton

```php
<?php
class mw_service_aportes_root extends mwmod_mw_service_user_root {
    public $authApiToken = true;
    public $authPwdBaseToken = false;

    function __construct($baseurl = false){
        $this->initAsRoot($baseurl);
        $this->cod = "aportes";
    }

    function createChildByMethod_saldos($cod){
        return new mw_service_aportes_saldos($cod, $this);
    }

    function doExecOk($path = false){
        // return an index of available resources
    }
}
```

## Rules for agents

1. Before creating token tables or custom validations, check this layer.
2. New endpoints belong here, not in a standalone script under `public_html`.
3. Reuse core users, roles and permissions: token scope is intersected automatically.
4. If an endpoint is public by design (a receipt link, for example), document it and bound it
   with a resource token, an IP allow-list or an expiry.
