# Class Autoloading

> The prefix-to-file mapping that decides where every `mwmod_mw_*` and
> `mwap_<prefix>_*` class lives. Verified against
> `src/mwap/core/mwautoloadmanager/{man,prefman,subprefman}.php` and
> `src/mwap/preinit.php`.

## What is registered

`preinit.php` creates one `mw_autoload_manager` and adds three sub-prefix
managers under the default prefix `mwmod`:

```php
$GLOBALS["__mw_autoload_manager"] = new mw_autoload_manager();
->create_and_add_sub_pref_man("mw",     mwap/modules/mw,        "mwmod");
->create_and_add_sub_pref_man("cus",    mwap/modules/cus,       "mwcus");
->create_and_add_sub_pref_man("common", mwap/modules/mwcommon,  "mwcommon");
```

Note the parent prefixes: the folders are `mw`, `cus` and `mwcommon`, but the
class prefixes are `mwmod`, `mwcus` and `mwcommon`. A class in
`modules/mwcommon/currency/currencyman.php` is therefore
`mwcommon_common_currency_currencyman`.

Then `spl_autoload_register('__autoloadMW')` routes every unknown class through
`do_autoload()`. The project adds its own in `src/app/init.php`:

```php
$GLOBALS["__mw_autoload_manager"]->create_and_add_sub_pref_man(
    "palpung",                                  // sub-prefix
    dirname(dirname(__FILE__))."/mwap/modules/palpung",  // root
    "mwap"                                      // parent prefix
);
```

The signature is `create_and_add_sub_pref_man($subpref, $path, $pref = "mwmod")`
(`man.php:192`). **The sub-prefix must match the folder name**; the class name is
`<pref>_<subpref>_<segments>`.

## Resolution order

`getAutoloaderForClass()` (`man.php:305`) tries, in order:

1. **Namespace prefix manager** if the name contains `\` and a namespace prefix
   was registered.
2. **Prefix manager** for the first underscore-separated segment
   (`mwmod`, `mwap`, `mwtheme`, ...).
3. **Special autoloaders** registered with `addSpecialAutoloader()`.

If none matches, the class is not loaded, and you get a "class not found" fatal.

## File mapping

The class used by `create_and_add_sub_pref_man()` is
`mw_autoload_subprefmanfilebased_width_subclases`
(`subprefman.php:551`). It strips `<pref>_<subpref>_`, splits the remainder on
`_`, and turns it into a path:

```
<module root>/<segment>/<segment>/....php
```

Examples:

| Class | File |
|---|---|
| `mwmod_mw_manager_man` | `modules/mw/manager/man.php` |
| `mwmod_mw_ui2_def_main_admin` | `modules/mw/ui2/def/main/admin.php` |
| `mwmod_mw_db_migrations_itemabs` | `modules/mw/db/migrations/itemabs.php` |
| `mwcommon_common_currency_currencyman` | `modules/mwcommon/currency/currencyman.php` |
| `mwap_palpung_aportes_man` | `modules/palpung/aportes/man.php` |
| `mwap_palpung_uiadmin_main` | `modules/palpung/uiadmin/main.php` |
| `mwtheme_default_mainuitemplate` | `modules/themes/default/mainuitemplate.php` |

Notes:

- The last segment is the filename **without** `.php`; every other segment is a
  directory. There are no exceptions for casing: the file must match exactly.
- The module root comes from the registration path; moving a module means updating
  `app/init.php`, not the class name.
- A variant `mw_autoload_subprefmanfilebased_width_subclases_alt` supports an
  alternative folder before the default one (`def`); it is used where a framework
  class can be overridden without touching the original file.

## Debugging

- `$GLOBALS["__mw_autoload_manager"]->output_error = true` prints resolution
  errors; `preinit.php` does not set it.
- `silentMode` suppresses output entirely; `startReporting()` /
  `endReporting()` collect a report per class, and `keep_reports = true` keeps
  them. Use these in a debug subinterface, not in production.
- `class_exists($name, false)` is the fast check that does not trigger the
  autoloader; the manager has its own `class_exists()` wrapper that reports
  `class_exists` vs `loaded`.

## Common failures

| Symptom | Cause |
|---|---|
| class not found for a project class | prefix/sub-prefix mismatch with the folder, or missing registration |
| class found in `modules/mw` but not in the project | `mwap` manager not registered, or wrong parent prefix |
| case-sensitive failure on Linux only | filename case differs from the class segments |
| works until a deploy | the file was added but `app/init.php` was not committed |
| theme class not found | theme registered with prefix `mwtheme` but folder is not `modules/themes/<code>` |

## Rules for agents

1. Never require a class file by hand. Register the prefix and let the autoloader
   resolve it.
2. Create the file path from the class name before writing the class; if they
   disagree, the class will never load.
3. Keep one class per file, file name equal to the last segment, lowercase.
4. Register a new module exactly once, in `src/app/init.php`, with the real folder
   name as sub-prefix.
5. When a class "does not exist", check the mapping table first; do not add
   `include` statements as a workaround.
