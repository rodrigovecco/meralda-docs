# Assets, Templates, Themes and Content Fragments

> How CSS/JS get onto the page, how the HTML shell is assembled, where themes hook
> in, and how editable HTML fragments work. Verified against `html/manager`,
> `ui/main`, `ui2`, `uitemplates` and `data/fixcontent`.

## Asset managers

Two managers, one per asset type:

| Manager | Class | Default path |
|---|---|---|
| CSS | `mwmod_mw_html_manager_css` (`html/manager/css.php`) | `/res/css/` |
| JS | `mwmod_mw_html_manager_js` (`html/manager/js.php`) | `/res/js/` |

Both extend `mwmod_mw_html_manager_abs` and expose the same API:

```php
$manager->add_item_by_cod("mi.css");                  // relative to the default path
$manager->add_item_by_cod_def_path("main.js");
$manager->add_item_by_item(new mwmod_mw_html_manager_item_css("x", "/res/x.css"));
$manager->remove_item("x");
$manager->item_exists("x");
```

Items carry a code (unique), a source, optional attributes and a `bottom` flag.
Declaration order is insertion order. Top items go into `<head>`; bottom items are
emitted at the end of the body by the template
(`uitemplates/sbadmin/template/main.php:27`).

### Cache busting

`mwmod_mw_html_manager_item_abs::add_version_to_src()` appends `?v=<filemtime>` to
local sources that resolve to a real file under the docroot. External URLs, relative
paths and sources that already contain `?` are left untouched. This exists because
Apache serves static files with only `Last-Modified`, and browsers apply heuristic
freshness; without it a deployed JS fix can go unseen for hours.

### Where to add assets

In a main UI class:

```php
function add_default_css_sheets($cssmanager) {
    parent::add_default_css_sheets($cssmanager);
    $cssmanager->add_item_by_cod_def_path("mi-modulo.css");
}

function add_default_js_scripts_sub($jsmanager) {
    $jsmanager->add_item_by_cod_def_path("mi-modulo.js");
}
```

The base already adds jQuery and `main.js`
(`ui/main/uimainabs.php::add_default_js_scripts()`). Do not add jQuery twice; the
manager de-duplicates by code, but different codes for the same file break ordering.

## The HTML shell

```
mwmod_mw_ui_main_uimainabs
  ├─ create_template() → mwmod_mw_ui_main_uimaintemplate
  │     └─ sbadmin main template (uitemplates/sbadmin/template/main.php)
  │           └─ ui2 template (ui2/template/main.php) when using UI2
  └─ cssmanager / jsmanager
```

- `get_page_title()` reads `pagetitle` from the current language config.
- `get_page_html_style()` and `get_page_html_head_js()` declare the queued assets
  and clear the "new items" list.
- The template prints head, navigation, side menu, content and footer.

UI2 is a parallel stack, not an upgrade of the old one:

```
mwmod_mw_uitemplates_sbadmin_main
├── mwmod_mw_ui_def_main_def → _admin        (legacy look)
└── mwmod_mw_ui2_main → ui2_def_main_def → ui2_def_main_admin
```

`mwmod_mw_ui2_main::create_template()` returns `mwmod_mw_ui2_template_main`,
which loads Bootstrap 5.2.3, the UI2 CSS stack
(`/res/meralda/ui2/css/{bootstrap,fonts,variables,layout,components,theme}.css`)
and `scripts.js` at the bottom.

## Themes

A theme is two submodules that share a code:

- PHP: `src/mwap/modules/themes/<code>/`, classes prefixed `mwtheme_<code>_*`;
- public: `src/public_html/res/themes/<code>/`, CSS/JS/images.

Registration in `src/app/init.php`:

```php
$GLOBALS["__mw_autoload_manager"]->create_and_add_sub_pref_man(
    "default",
    dirname(dirname(__FILE__))."/mwap/modules/themes/default",
    "mwtheme"
);
```

Activation: return the theme template from `create_template()`:

```php
class mwap_myapp_uiadmin_main extends mwmod_mw_ui2_def_main_admin {
    function create_template() {
        return new mwtheme_default_mainuitemplate($this);
    }
}
```

The default theme deliberately loads **no** colour scheme; extend it and add one of
`summer-sunflower.css`, `dark-ocean.css`, `corporate-blue.css`, or override the
CSS variables. Details and the variable reference:
`ai/user-interfaces/custom-theme.md` and
`ai/user-interfaces/themes/css-variables-reference.md`.

## Content fragments

Editable HTML lives in `src/app/content/` and is read through
`mwmod_mw_data_fixcontent_*`:

```php
$fixcontent = new mwmod_mw_data_fixcontent_item("login/panelhead.html");
if ($html = $fixcontent->getContentHTML()) {
    $panel_head->add_cont($html);
}
```

That exact call is how the login header works in both UI stacks
(`ui2/sub/uilogin.php:189`, `uitemplates/sbadmin/sub/uilogin.php:155`). Items also
support placeholders (`setPHValue()`, `getPHSrc()`) and `saveContent()` for
in-app editing.

Known fragment paths: `login/panelhead.html`, `pages/welcome.html`,
`pages/notfound.html`.

## Public asset layout

```
src/public_html/res/
    js/           framework JS (submodule)
    css/          framework CSS (submodule)
    meralda/ui2/  UI2 CSS + JS + logo
    themes/<code>/ theme CSS/JS
    icons/        glyphicons, fontawesome
    dx/           DevExtreme
    thirdparty/   vendored libs (submodule)
    modules/      per-module assets
```

Every `res/*` folder that can hold uploaded or third-party files ships its own
`.htaccess`; when you add a folder, copy the pattern.

## Rules for agents

1. Register assets through the managers; never echo a raw `<script>` or `<link>`
   in a subinterface.
2. Put project assets in `/res/modules/<module>/...` (or the theme folder), not in
   the framework's own submodules.
3. Give each item a stable code; changing the code changes the order and can break
   dependencies.
4. Use `bottom = true` for scripts that need the DOM, and let the template emit
   them.
5. Override a theme by extending `mwtheme_<code>_mainuitemplate`; do not edit
   `ui2/template/main.php` in place.
