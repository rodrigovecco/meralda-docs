# Capa de servicios y API con tokens

> Documento que faltaba en la documentación del framework: cómo exponer endpoints HTTP
> autenticados sin inventar un esquema propio. Si vas a construir una API, leé esto antes.

## Qué resuelve

Meralda ya trae una capa de servicios bajo `public_html/service/` con jerarquía de rutas,
autenticación por token, códigos de rechazo configurables y acceso a la IP del cliente.
No hace falta crear tablas de tokens propias ni validaciones a mano.

## Entrypoint y jerarquía

```
src/public_html/service/
    <modulo>/service.php        ← raíz del módulo
    <modulo>/init.php           ← bootstrap
src/mwap/modules/mw/service/
    abs.php                     ← mwmod_mw_service_abs (base común)
    base.php                    ← mwmod_mw_service_base (hijos, isAllowed)
    user/root.php               ← raíz con autenticación de usuario
    whoami/root.php             ← ejemplo mínimo
    test/test.php               ← ejemplo con hijos
```

Cada servicio extiende `mwmod_mw_service_base`; los hijos se crean con
`createChildByMethod_<cod>()` o `createChildByNum()`, y `autocreateChildrenCods`
permite declararlos en bloque.

## Autenticación

`mwmod_mw_service_user_root` ya trae dos modos, que se activan con flags públicos:

| Flag | Qué valida | Permisos |
|---|---|---|
| `$authApiToken = true` | JWT `type=apitoken` emitido por el core, verificado contra la tabla de tokens | Intersección entre permisos del usuario y el alcance declarado del token |
| `$authPwdBaseToken = true` | JWT atado a la contraseña del usuario | Permisos completos del usuario |

El token llega como Bearer (`getRequestTokenBearer()`). El inicio de sesión de servicio se
hace con `login_user_api_token_mode()` o `login_user_service_mode()`, y a partir de ahí
`allow()` funciona igual que en la UI.

## Rechazos

```php
$this->authFailUnauthenticated();   // 401
$this->authFailForbidden();         // 403
$this->authFailNotFound();          // 404, modo sigiloso para escaners y fail2ban
$this->authFailSilent = true;       // sin cuerpo de respuesta
```

## Restricción por IP

`mwmod_mw_service_abs::getRequestIP()` devuelve el IP del cliente. La forma correcta de
restringir es sobreescribir `isAllowed()` en el servicio:

```php
public $allowedIps = array("100.123.150.92");

function isAllowed(){
    if(!in_array($this->getRequestIP(), $this->allowedIps, true)){
        return false;
    }
    return parent::isAllowed();
}
```

## Cuerpo de la petición

- `$this->JsonRequestBodyData` expone el JSON recibido como `mwmod_mw_data_var_man`.
- `$this->JsonPostKey` (por defecto `json_data`) permite aceptar el JSON dentro de un campo POST.

## Esqueleto mínimo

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
        // devolver un índice de recursos disponibles
    }
}
```

## Reglas para agentes

1. Antes de crear tablas de token o validaciones propias, revisar esta capa.
2. Los endpoints nuevos van como servicio, no como script suelto en `public_html`.
3. Reusar usuarios, roles y permisos del core: el alcance del token se intersecta solo.
4. Si el endpoint es público por diseño (por ejemplo un recibo), documentarlo y limitarlo
   por token de recurso, IP o caducidad.
