# Shared Submodule Change Log

> **AI Assistant Guide**: Record of changes made to directories that are **git submodules**
> (`src/mwap/modules/mw`, `src/mwap/modules/tidyb`, `src/public_html/res/tidyb`, …). Those
> directories are shared by every project running the Meralda core, so a change here can reach
> `tidybuses`, `tidybuses-staging`, `infrarelay` and any other site at a different time.
>
> Read this file **before changing anything** under those paths, and add an entry **after** doing
> it. Each entry states: what changed, whether old behaviour is preserved, and how to roll back.
>
> Companion docs: `core-upgrade-guide.md` (which paths are submodules), `ui-development.md`
> (UI class hierarchy).

## Why a project can break after a framework change

Each project pins its own commit of every submodule. Two consequences:

1. A site can be serving **older** submodule code than the one in this repository. Compare before
   blaming the change:
   ```bash
   git -C src/mwap/modules/mw log --oneline -1
   git -C src/mwap/modules/tidyb log --oneline -1
   git -C src/public_html/res/tidyb log --oneline -1
   ```
2. A deploy only copies what the *deploying* project pins.
   `ubuntu/staging-update.sh` / `prod-update.sh` run
   `git submodule update --init --recursive`, i.e. they honour the pin of the main repo.
   Another project needs an explicit bump:
   ```bash
   git -C <other-project> submodule update --remote src/mwap/modules/mw
   git -C <other-project> add src/mwap/modules/mw   # commit the new pointer
   ```

To verify what a live site is actually serving (works without logging in):

```powershell
(Invoke-WebRequest "https://<host>/res/tidyb/hubui/vehicles.js" -UseBasicParsing).Content -match '<some new identifier>'
```

---

## 2026-12-08 — A protected folder is refused, not reported as empty

**Scope**: `src/mwap/modules/mw` (`staticfiles/man.php`, `staticfiles/tools.php`,
`staticfiles/ui/adminui.php`). Affects any area that declares `get_protected_paths()` —
a folder inside a static website that holds application code rather than content (the
draft's `/get` router in this project is the case that exposed it).

### The defect

`list_dir()` filtered protected entries out of the entries OF a directory, but when the
requested directory WAS the protected one it answered normally:

```json
{"ok":true,"path":"get","url":"…/get","count":0,"items":[]}
```

The folder was not empty — it held `route.php`. A person reads `count: 0` as "nothing to
see"; a model reads it as "an empty folder I may write into", and then spends a call
being refused. It also published the URL of a folder whose every operation is refused,
which contradicts the promise already written in `get_protected_paths()`: *"refused by
every guard: no write, no upload, no folder, no rename, no delete, and nothing below it
either."*

### Changed

| File | Change |
|---|---|
| `staticfiles/man.php` | `list_dir()` returns `false` when the requested path is protected |
| `staticfiles/tools.php` | `files.list` answers with `explain_protected_path()` instead of `Folder not found.` |
| `staticfiles/ui/adminui.php` | the panel's list command makes the same distinction |

| Repo | Commit |
|---|---|
| `src/mwap/modules/mw` | `b6a5b9d` |

### Old behaviour preserved

Listing the ROOT of an area is unchanged, and protected entries are still left out of it,
so the panel shows the same rows as before. Areas that declare no protected paths
(`get_protected_paths()` returns `array()`) are untouched: `is_protected_path()` is `false`
for every path and `list_dir()` behaves exactly as it did. `false` from `list_dir()` already
meant "cannot be listed", so every existing caller keeps working — only the message
changes, and only for a protected path.

### Roll back

```bash
git -C src/mwap/modules/mw revert b6a5b9d
git add src/mwap/modules/mw && git commit -m "submodules: pin mw at the previous commit"
```

---

## 2026-11-06 — Mobile layout for the "My vehicles" live map

**Scope**: `tidyb` + `res/tidyb`. Affects the hub UI of every site that uses these submodules.

### Committed

| Repo | Commit | Files |
|---|---|---|
| `src/public_html/res/tidyb` | `9a228b6` | `common/tripmap.js`, `hubui/vehicles.js` |
| `src/mwap/modules/tidyb` | `fc33088` | `hubui/ui/myvehicle/map.php` |
| main repo | `9583977` | submodule pointers |

**`common/tripmap.js` (`mwap_tidyB_trip_map`) — new opt-in properties**

| Property | Default (= previous behaviour) | Effect |
|---|---|---|
| `hideAllStops` | `false` | Skips every stop marker (paraderos) |
| `traceLineOpacity` | `0.8` | Polyline opacity |
| `traceLineWeight` | `4` | Polyline width |
| `arrowOpacity` | `1` | Direction-arrow opacity |
| `fitBoundsOnSetData` | `true` | `setData()` fits the map to the data bounds |

`data.stops` is now guarded with `Array.isArray`, so a trip payload without stops no longer throws.

**`hubui/vehicles.js` (`mwap_tidyB_vehicles_ui`) — view options**

`this.mapOptions` is read from `ui_js_init_params.mapOptions` by `readMapOptions()`:

```
hideBusStops, routeOpacity, routeWeight, arrowOpacity,
directionArrowsEvery (0 = no arrows), fitRoutesOnLoad,
centerOnVehicles, followSelectedVehicle, selectedVehicleZoom
```

Defaults reproduce the classic report exactly (stops drawn, opaque lines, arrows on every segment,
map fitted to the routes, no camera override). New camera helpers: `centerOnVehicle()`,
`fitToVehicles()`, `fitToRoutes()`, `applyVehicleCamera()`. The vehicle selector now only moves the
camera; clearing it re-frames all vehicles.

**`hubui/ui/myvehicle/map.php`** — mobile-first layout: map first in the DOM and full width,
legend below it on narrow screens, vehicle selector floating over the map; sets the
`mapOptions` above.

### Also part of this change

| File | Change |
|---|---|
| `tidyb/hubui/ui/myvehicle/map.php` | styles moved out of inline attributes into classes + `renderMapStyles()` with a `max-width: 767.98px` media query (trims the hub padding so the map uses ~82 % of a phone width instead of ~64 %); sets `$uiHeaderCollapsedByDefault = true` |
| `mw/ui/sub/uiabs.php`, `mw/uitemplates/sbadmin/template/main.php` | collapsible header + sub-menu toggle — see the next entry |

### Risk

* `mwap_tidyB_RouteItem` is **also** used by `hubui/currentdiligences.js`. Its new
  `applyMapOptions()` returns immediately when the UI has no `mapOptions`, so that report is
  untouched.
* All new defaults equal the previous hard-coded values; no site needs to change code.

### Rollback

```bash
git -C src/public_html/res/tidyb revert --no-edit 9a228b6   # or: checkout <prev> -- common/tripmap.js hubui/vehicles.js
git -C src/mwap/modules/tidyb revert --no-edit fc33088
git -C src/mwap/modules/tidyb checkout -- hubui/ui/myvehicle/map.php   # drop pending edits
```


---

## 2026-11-06 — Framework: collapsible UI header + sub-menu toggle on the title line

**Scope**: `src/mwap/modules/mw` — `ui/sub/uiabs.php` and `uitemplates/sbadmin/template/main.php`.
**This is core framework code**, inherited by every UI class of every project.

> Status: **uncommitted when this entry was written, verified on the local site only.** The defaults
> reproduce the previous rendering, so pulling it into another project is visually a no-op.

### `ui/sub/uiabs.php` — `mwmod_mw_ui_sub_uiabs`

| Member | Default | Meaning |
|---|---|---|
| `public $uiHeaderCollapsible` | `true` | The user may collapse this header |
| `public $uiHeaderCollapsedByDefault` | `false` | Start collapsed when the browser has no stored choice |
| `is_ui_header_collapsible()` | — | Permission only (reads the flag) |
| `is_ui_header_collapsed_by_default()` | — | Reads the flag, then falls back to the parent subinterface |

`is_ui_header_collapsible()` deliberately does **not** inspect the menu: asking a parent for the
sub-menu builds a brand new menu object on every call (`create_sub_interface_mnu_for_sub_interface()`
returns a fresh `mwmod_mw_mnu_mnu`). The template already knows whether a header and/or menu exist,
so it makes that decision and caches it.

Only a UI that sets `$uiHeaderCollapsedByDefault = true` opts in. The rule for this project is
*"collapsed only where the vertical space is really needed"* (the `myvehicle` map), never globally.

### `uitemplates/sbadmin/template/main.php`

| Member | Purpose |
|---|---|
| `$uiHeaderToggleEnabled` (`true`) | Set to `false` in a subclass to drop the button entirely |
| `get_sub_interface_mnu_for($su)` | Menu, built **once** per subinterface and cached |
| `is_ui_header_collapsible_for($su)` | Header exists **or** menu exists (cached) |
| `add_ui_header_toggle($nav,$su)` | Chevron button in the topbar, **left of the sidebar hamburger** |
| `get_sub_interface_mnu_toggle_html($su,$inline)` | Sub-menu toggle: `fa-list-ul`, on the title line |
| `get_ui_header_zone_open_html($su)` | Opens `#mwUIHeaderZone` around header + menu |
| `output_ui_header_toggle_assets()` | Emits the CSS and the toggle script once per page |

#### Topbar gotchas found here (2026-11-06, commit `2dfde5b`)

* The sidebar hamburger used to carry `order-1 order-lg-0`. On a phone the flex layout pushed it
  **after** the brand and the user menu, so it landed at `x=365` with `43px` of width on a `390px`
  screen — outside the viewport. With the new header chevron also in the topbar, the visible result
  was "the sidebar hamburger disappeared". Both buttons are now pinned with `order:0`.
* `ui2`'s `layout.css` styles `.sb-topnav #sidebarToggle` **with an id**, so a class-based rule loses
  even when it is more specific by class count. Zeroing margins/padding to remove the gap between the
  two icons has to be written as `.sb-topnav #mwUIHeaderToggle, .sb-topnav #sidebarToggle`.
* Below 992 px the brand had a fixed width and pushed the user menu off the right edge; it now
  shrinks and ellipsizes (`flex:1 1 auto; min-width:0; overflow:hidden`).

Rendering changes:

* `exec_page_body_sub_interface_bootstrap()` wraps the breadcrumb/title row **and** the sub-menu row
  in `<div id="mwUIHeaderZone" class="mw-ui-header-zone">`, closed right after
  `exec_sub_interface_mnu()`.
* `exec_sub_interface_mnu()` **no longer prints a `navbar-toggler`**. That toggle now lives on the
  title line (`fa-list-ul` icon, right-aligned, only below 992 px): two hamburgers in a row were
  indistinguishable from the sidebar one.
* **The whole collapse is narrow-screen only (`max-width: 991.98px`).** The chevron is
  `display:none` by default and the `.mw-ui-header-collapsed` rule that hides the zone exists *only*
  inside the media query, so on a desktop the header is always shown and there is no button to press.
  Do not move either rule out of the media query: the "collapsed" class can stay on the zone after a
  rotation or a resize, and on a wide viewport it must be inert.
* State is **not persisted**: `data-mw-ui-collapsed` on `#mwUIHeaderZone` is the only source of
  truth, so every page load starts from what the UI declared on the server (expanded unless the class
  sets `$uiHeaderCollapsedByDefault = true`). Toggling only affects the current view; refreshing — or
  navigating to any other screen — goes back to that screen's own default. *(An earlier revision kept
  the choice in `localStorage`; it was removed on request because a collapsed screen stayed collapsed
  after reload, including on pages that never asked for it.)*
* On toggle the template dispatches a `resize` event so the Google map / DevExtreme widgets recompute
  their size. A view can define `window.mw_ui_header_on_toggle(collapsed)` to react.

### Risk

* Header markup is unchanged except for one extra `<button>` inside `.mw-subinterface-header` and the
  new wrapper `<div>`. Selectors like `.mw-subinterface-header > .mw-subinterface-header-route` still
  match; selectors that assume the header row is a direct child of `.container-fluid` do not.
* The sub-menu no longer has its own `navbar-toggler`; page code looking for it will not find it.
  Search for `navbar-toggler` in project code before bumping the pin.
* The topbar markup **changed position**: `#sidebarToggle` no longer has `order-1 order-lg-0` and now
  sits immediately after the header toggle. Any project CSS or JS that relied on the old order
  classes must be reviewed.
* `mwmod_mw_uitemplates_sbadmin_main`, `ui2` and `ui/def/main/def` inherit all of this. The other
  template family (`mwmod_mw_bootstrap_ui_template_main`) is **not** touched and keeps its old
  behaviour.
* Name collisions: `uiHeaderCollapsible`, `uiHeaderCollapsedByDefault`, `is_ui_header_collapsible` and
  `is_ui_header_collapsed_by_default` did not exist anywhere in the workspace before this change
  (verified by search).

### Verification checklist after pulling the change into another project

1. `php -l` on both files.
2. A screen with a sub-menu (e.g. `ui=routes` → a route → *Trips*) at desktop width: breadcrumb,
   title and tabs identical to before, plus one chevron in the topbar.
3. Narrow the window below 992 px: the tabs collapse and a `fa-list-ul` button appears at the right of
   the title line; it must expand/collapse the tabs.
4. Toggle the topbar chevron: header + tabs hide together, the icon flips and the title switches
   between *Ocultar encabezado* / *Mostrar encabezado*. Then **reload**: the page must come back to
   its own default (expanded, unless the UI opted out), not to the state left behind.
5. Grid screens (`mw_ui_grid_remote`): collapsing must not break DevExtreme popups (the `resize`
   event is dispatched for that).
6. Phone width: the map/legend screens still fill the width.

### Rollback

```bash
git -C src/mwap/modules/mw checkout -- ui/sub/uiabs.php uitemplates/sbadmin/template/main.php
git -C src/mwap/modules/mw revert --no-edit <commit>        # once committed
```