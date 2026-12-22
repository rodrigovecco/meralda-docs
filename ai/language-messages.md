# Language Messages (`lng_get_msg_txt`) and the Catalogues

How a PHP-authored string becomes a translated string, where it is stored, which
file a given class reads, and how to find and fix the ones that are still in the
wrong language.

Scope: this covers text **authored in PHP** — labels, titles, buttons, refusals,
e-mail bodies. Text authored in JavaScript/React lives in the front end and is not
in these catalogues.

---

## 1. One call, end to end

```php
$this->lng_get_msg_txt("quiz_correct", "Número(s) de la opción correcta")
```

```
lng_get_msg_txt($cod, $def, $params)
  │
  ├─ the object has its own group?  (get_lngmsgsmancod() → "def", "mm", "phphealth", …)
  │     └─ mwmod_mw_lng_msg_man::get_msg_txt($cod, $def, $params)
  │           ├─ 1. lngmsgs/<current language>/<group>.txt   ← the language the visitor asked for
  │           ├─ 2. lngmsgs/def/<group>.txt                  ← the fallback, AND English
  │           └─ 3. $def                                     ← the text typed at the call site
  │
  └─ no group (or it could not be built)?
        └─ lng_common_get_msg_txt($cod, $def, $params)  → group "common", same three steps
```

Three things follow from that order, and they explain almost every bug in this area:

1. **English is not a language folder, it is `def/`.** There is no `lngmsgs/en/`.
   `def/` is what an English request reads, and it is also what *every other*
   language falls back to. A Spanish sentence in `def/` is read by English
   visitors and by any language that has no entry of its own.
2. **A non-English folder lists only what differs.** `lngmsgs/es/` is an override
   layer, not a copy. A code missing there falls through to `def/`.
3. **`$def` is the last resort, and it is returned verbatim.** If the code is in
   no catalogue, the caller gets the raw default — placeholders included, see §5.

The steps are implemented in:

| Class | File | Role |
|---|---|---|
| `mwmod_mw_lng_lngman` | `src/mwap/modules/mw/lng/lngman.php` | Owns one message manager per group; `format_msg()` for `%key%`. |
| `mwmod_mw_lng_msg_man` | `src/mwap/modules/mw/lng/msg/man.php` | One per group. The three-step lookup above. |
| `mwmod_mw_lng_msg_lngmanabs` | `src/mwap/modules/mw/lng/msg/lngmanabs.php` | Base reader: file path, line parsing. |
| `mwmod_mw_lng_msg_bylngman` | `src/mwap/modules/mw/lng/msg/bylngman.php` | Reads `lngmsgs/<language>/<group>.txt`. |
| `mwmod_mw_lng_msg_lngdefman` | `src/mwap/modules/mw/lng/msg/lngdefman.php` | Reads **and rewrites** `lngmsgs/def/<group>.txt`. |
| `mwmod_mw_lng_msg_item` | `src/mwap/modules/mw/lng/msg/item.php` | One message: code + text, `%key%` substitution. |
| `mw_apsubbaseobj` | `src/mwap/core/coreclasses.php` | `lng_get_msg_txt()`, `lng_common_get_msg_txt()`, `get_lngmsgsmancod()`. |

---

## 2. Which file does a class read?

Every object asks `get_lngmsgsmancod()` for its group, and the group is the file
name:

| Class says | Reads |
|---|---|
| nothing (base default) | `lngmsgs/<lng>/def.txt` |
| `$this->set_lngmsgsmancod("mm")` | `lngmsgs/<lng>/mm.txt` |
| `function get_lngmsgsmancod(){ return "phphealth"; }` | `lngmsgs/<lng>/phphealth.txt` |
| `lng_common_get_msg_txt(...)` | `lngmsgs/<lng>/common.txt`, always |

The lookup for the group, in order (`mwmod_mw_ui_sub_uiabs::get_lngmsgsmancod()`):

1. the parent subinterface's group — so a whole screen shares its parent's file;
2. then `mainap->get_lngmsgsmancod()`, which answers `"def"`;
3. then `"def"`.

Two consequences worth knowing before you add a code:

- A message used on a screen inherits the **parent's** group. Putting a code in
  `def/` when the screen reads `mm/` changes nothing at all.
- A group declared on the object itself wins over the parent: `mm/stats/man.php`
  sets `"mm"` so its labels live with the rest of the module's text, and
  `mwmod_mw_util_phphealth` declares `"phphealth"` so its 156 strings stay out of
  the shared file.

---

## 3. The file format

One message per line, no header, no comments:

```
quiz_correct Número(s) de la opción correcta
quiz_draw Cuántas pide un intento
subMenu Submenu
```

Rules, all of them enforced by `lngmanabs::create_item_by_line()`:

- **`<code><space><text>`** — the line is split on the **first** space only, so the
  text may contain spaces. The whole line is trimmed first.
- **The code must be alphanumeric plus underscores.** A line whose code contains
  anything else is not a message and is dropped silently. This is why comments
  are impossible: `# a note` is a line with the code `#`, and it disappears.
- **The text must not be empty** — whitespace-only lines are dropped.
- **One physical line per message.** `get_txt_file_line()` escapes `\t`, `\n` and
  `\r` on write, but the reader never unescapes them, so a message containing a
  newline comes back as a literal `\n` and the visitor sees the backslash.
- **A duplicated code is not an error** — the last definition wins, because items
  are kept in a map keyed by code.
- **The same code in two groups is two unrelated messages.** Nothing is shared.

Keep them **LF**. A `\r` that survives into the file ends up inside the message
text, where it is invisible in every editor and in the browser. Projects pin this
in `.gitattributes`:

```gitattributes
src/mwap/lngmsgs/**/*.txt text eol=lf
```

---

## 4. Naming

There is no naming convention enforced by the framework, so the convention is the
only thing keeping the catalogues readable. In practice:

- one prefix per screen or feature: `phpHealth*`, `perm_*`, `quiz_*`, `stats_*`;
- reusing a generic code (`save`, `cancel`, `yes`) is fine and desirable — the
  catalogue is shared, and a second `save` for the same word is noise;
- a code that is really a capability identifier (`perm_editmydata`) is resolved as
  `"perm_" . $code` at the display site with the English name as the default, so
  the menu of permissions gets translated without editing the module that
  registers them.

---

## 5. Placeholders

Two different mechanisms, do not mix them:

```php
// 1. Catalogue placeholders: %name%, substituted by the item itself.
$this->lng_get_msg_txt(
    "password_min_length",
    "The password must be at least %min% characters long",
    array("min" => $minLen)
);

// 2. sprintf at the call site, for numbers and widths.
sprintf($this->lng_get_msg_txt("stats_seconds", "%s s"), $seconds);
```

**Never interpolate a PHP variable into the default text:**

```php
// WRONG — the catalogue line is written once and can never be right again.
$this->lng_get_msg_txt("password_min_length", "At least $minLen characters")
```

The line that gets registered is the text with the value baked in. Change the
policy to 12 characters and the English catalogue still says 8, in a language
nobody chose to freeze.

**A default carrying a placeholder must exist in a catalogue.** When the code is
missing, `man::get_msg_txt()` returns `$def` **without** substituting anything, so
the visitor reads `%min%`. The substitution only happens on a real item.

---

## 6. Registering: letting the running site write the to-do list

`register_lng_msg = "y"` in `src/app/cfg.ini` (deployment fact, not in the repo).

What it does, mechanically:

1. `mwmod_mw_ap_def::on_shutdown()` runs at the end of every request;
2. if the flag is on, it calls `lngman->re_write_def_msgs_mans_if_needed()`;
3. if **any** code was asked for during that request with a default and had no
   entry in `lngmsgs/def/<group>.txt`, the group's file is **rewritten whole**:
   truncated (`fopen(..., "w")`) and written from memory, one line per item, LF.

So the flag turns "read 1300 PHP files looking for strings" into: visit the
screens, look at what the site wrote.

```bash
# 1. Turn it on (dev/QA only)
#    src/app/cfg.ini  (server: ~/apihome/app/cfg.ini)
register_lng_msg = "y"

# 2. Walk the screens. Every message the request asked for lands in the def catalogue
#    with the text typed at its call site, whether that text is English or Spanish.
git diff src/mwap/lngmsgs            # ← the worklist, one line per new code
git status --short src/mwap/lngmsgs

# 3. Translate. English goes in def/, Spanish in es/.
#    A line whose text is already Spanish in def/ is a leak to fix, not a translation.

# 4. Validate
pwsh -File scripts/check-lng-catalogue.ps1
pwsh -File scripts/harvest-lng-msgs.ps1 -Scan

# 5. Turn it off
register_lng_msg = "n"
```

### What the flag costs

- **Registering is not translating.** It copies the call-site default into the
  **English** file. The framework's own call sites are written in Spanish, so the
  first visit to a screen typically registers Spanish sentences into `def/`, which
  then read as Spanish to an English visitor. That is the point — it makes the
  problem visible — but it is a regression until you translate the lines.
- **It writes on the request, not on your command.** The file can change under
  you while you edit it, and two concurrent requests that register at the same
  moment both truncate it (the second write wins). Do not leave the flag on while
  editing a catalogue on a server other people are browsing.
- **It needs a writable catalogue.** A deploy that makes `lngmsgs/` read-only turns
  registration into a silent no-op (`fopen` returns false and the method exits).
- **Only the touched group is rewritten**, not every file.
- It belongs in development. In production the catalogues are content and are
  written by a deploy, not by a visitor's request.

---

## 7. The three checks

Cheap, and they find different things. Run them together.

| Tool | Question it answers | Limitation |
|---|---|---|
| `scripts/check-lng-catalogue.ps1` | Is any Spanish leaking into `def/`? Does every English code have a Spanish entry? | Reads the files, so it sees a leak in a flow nobody exercised. Heuristic for "is this text Spanish". |
| `scripts/harvest-lng-msgs.ps1 -Scan` | Which codes does a call site ask for that no catalogue has? | Exhaustive, but most of what it finds belongs to modules the installation does not run. |
| `scripts/check-lng-flows.ps1` | What does a visitor actually read, in each language? | Only the flows written into the script. |

`-Exercise` on the harvester drives real HTTP flows with `?lng=en` and needs
`register_lng_msg = "y"`.

None of them can tell you that a translation is *good* — only that it is in the
right language.

---

## 8. Traps, collected

| Symptom | Cause |
|---|---|
| The code is in the catalogue and still shows English/Spanish | It is in the wrong **group**. The screen reads `mm/`, the code is in `def/`. |
| Text shows `%min%` | The code is in no catalogue and the default carries a placeholder. |
| The same sentence appears three times in one file | Three call sites, three codes. Merge them. |
| Lines vanished from a catalogue after a page visit | They were comments (invalid codes), and the rewrite erased them. |
| A message ends in an invisible character | The file was written with CRLF. See §3. |
| A translated message is still English in one place | That place builds its text with `sprintf`/string concatenation instead of a message. |
| A permission name is never translated | The name is hardcoded English where the permission is registered. Resolve it as `perm_<code>` at the display site. |

---

## 9. Adding a new language

A language is a folder plus a `lng` item in the installation's language manager:

```bash
mkdir -p src/mwap/lngmsgs/pt
# copy only the codes that differ from the fallback; the rest fall through to def/
```

Every code added to `def/` afterwards must also be added to `pt/`, or a Portuguese
visitor reads English. `check-lng-catalogue.ps1` checks exactly this pairing, so
run it before a deploy.
