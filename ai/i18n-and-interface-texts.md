# Internationalisation: Languages, Message Files and Locales

> What is actually translated, where the strings live, how the fallback works, and
> what has to be wired by hand to support a second language. Verified against
> `src/mwap/modules/mw/lng`, `src/mwap/lngmsgs` and `src/app/lng`.

## Languages known to the app

`mwmod_mw_lng_lngman` keeps an ordered list. `mwmod_mw_ap_apabs::after_set_lng_manager()`
adds exactly one:

```php
function after_set_lng_manager($man){
    $man->add_lng_by_code("es","Español");
}
```

So a stock Meralda install is Spanish-only and index 0 is `es`. To add a language,
override that hook in the project AP class (or call `add_lng_by_code()` from
`app/init.php` after the manager exists). The order of registration **is** the
language index used by positional message lists.

Selecting a language at runtime:

```php
$ap->get_submanager("lng")->set_lng_by_code("en");
```

`$ap->set_lng_by_user()` delegates to `$user->set_ap_lng()`, which is an empty
hook in `users/userabs.php:531`. Per-user language is a project feature; the core
does not store or restore it.

## Two kinds of translation

### 1. Positional lists

`$ap->get_msg("Hola", "Hello")` uses `get_msg_by_list()`: the argument at the
current language index wins, index 0 is the fallback. Good for one-off strings in
code, bad for anything reused.

### 2. Coded message files

The normal path. Strings live in:

```
src/mwap/lngmsgs/<lng>/<namespace>.txt
```

Format: one entry per line, `<code> <message>` (single space, message may contain
spaces):

```
save Guardar
users Usuarios
there_are_X_OBJS_related Existen %num% %objs% relacionados.
```

Placeholders are `%name%` and are replaced from the params array passed to
`get_msg_txt()`. The parser splits on the first space and trims; escaped
`\t`, `\n`, `\r` are written by the tooling but not unescaped on read
(`lng/msg/lngmanabs.php::create_item_by_line()`), so avoid multi-line messages.

Namespaces:

- `common` is the default for UI helpers:
  `$this->lng_get_msg_txt("save","Guardar")` → `lngmsgs/es/common.txt`.
- Any object can set its own namespace with `set_lngmsgsmancod("system")`;
  managers/UI classes do this. The file is then `lngmsgs/<lng>/system.txt`.
- `def` is the fallback namespace used when a code is missing from the current
  language file (`mwmod_mw_lng_msg_lngdefman`).

Lookup order for a code: current language item → `def` item (creating it with the
provided default). That is why every call should pass a sensible default string in
the target language of the source file.

### 3. Auto-collecting missing strings

With `register_lng_msg = "y"` in `cfg.ini`, `mwmod_mw_ap_def::on_shutdown()`
calls `re_write_def_msgs_mans_if_needed()`, which appends newly requested codes to
the language file. It only runs when a call supplied a default; a missing code with
no default is simply returned as the code.

This writes into `src/mwap/lngmsgs/...`, inside the core submodule. Use it as a
development helper, then move the collected strings to a project-owned location or
commit them deliberately; do not leave it on in production.

## Locale configuration per language

`lng/lngitem.php::create_inicfg()` merges:

```
system:   src/mwap/lng/cfg/<code>.ini
instance: src/app/lng/cfg/<code>.ini   (wins)
```

Keys in the shipped `es.ini`:

| Key | Purpose |
|---|---|
| `locale` | server-side locale code |
| `globalize_locale_cod`, `globalize_locale_src`, `globalize_locale_mw_src` | Globalize culture files |
| `dxwebappjs_locale_code`, `dxwebappjs_locale_src`, `dxwebappjs_locale_src_full` | DevExtreme message bundle |
| `dxwebappjs_locale_override_src` | extra bundle merged after the main one |

The DevExtreme loader uses both files: the full dictionary first, then the override
(`loadMessages` merges, it does not replace).

## Mail templates

Mail bodies are not in `lngmsgs`. They are per-code folders with
`subject.txt`, `plain.txt` and `html.html`, resolved per language. See
`ai/mail-templates-and-queue.md`.

## Practical checklist for a second language

1. Register it with `add_lng_by_code()` in the AP class.
2. Add `src/app/lng/cfg/<code>.ini` with locale and JS bundle keys.
3. Add `src/app/cfg/lng/<code>/cfg.php` with `pagetitle` and `sitename`.
4. Copy the message namespaces you actually use to `lngmsgs/<code>/` — the core
   only ships `es`.
5. Add mail template overrides under `src/app/mailmsgs/<code>/` per message.
6. Test a form, a datagrid and an email; those three cover most strings.

## Rules for agents

1. Never hardcode a user-visible Spanish string without passing it as the default to
   `lng_get_msg_txt()`; otherwise extraction and translation cannot find it.
2. Put project strings in a project-owned namespace or file; do not edit
   `src/mwap/lngmsgs` as a habit.
3. Do not assume `en` exists. Check `get_lngs()` before switching.
4. Keep placeholders intact when translating; `%num%` is substituted literally.
5. When adding a language, update the locale INI, the page-title PHP file and the
   mail templates — a half-translated app is worse than a single-language one.
