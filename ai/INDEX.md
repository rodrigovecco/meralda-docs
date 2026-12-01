# Documentation Index

> Map of everything in this repository and the order to read it when starting a
> project. If two documents disagree, the one closest to the code wins — and the
> code wins over both.

## Reading order for a new project

1. **`agents/architecture-overview.md`** — source tree, boot chain, autoloader,
   where files belong.
2. **`ai/framework-bootstrap-and-entrypoints.md`** — what happens on each request,
   `/get`, `/service`, `/cronjobs`, and how paths are resolved.
3. **`ai/system-initialization-guide.md`** — how to explore an unknown installation.
4. **`agents/module-init.md`** — create the project's own module, register the
   prefix, replace `mw_app`.
5. **`agents/post-bootstrap-app-init.md`** — copy the demo app, configure the
   database, "divorce" the repository if needed.
6. **`ai/configuration-reference.md`** — `cfg.ini`, `cfg/*.php`, per-language
   config, and which keys do nothing.
7. **`agents/man-pattern.md`** + **`ai/manager-item-pattern.md`** — managers,
   items, lazy loaders.
8. **`ai/database-query-patterns.md`** and **`agents/db-migrations.md`** — tables,
   queries, migrations.
9. **`agents/ui-development.md`** and **`ai/user-interfaces/*`** — screens, grids,
   forms.
10. **`ai/users-sessions-and-permissions.md`** — login, roles, permissions, tokens.
11. **`agents/deployment.md`** — document root, rewrites, sessions, first deploy.

## agents/ — process guides

| Document | Use it for |
|---|---|
| `architecture-overview.md` | the 10-minute mental model of the framework |
| `module-init.md` | creating the project module from scratch |
| `post-bootstrap-app-init.md` | turning a fresh clone into a working app |
| `man-pattern.md` | the main manager and its lazy loaders |
| `module-development.md` | managers, items, collections, AJAX, PHPDoc in one pass |
| `ui-development.md` | UI hierarchy, grids, forms, subinterface codes |
| `db-migrations.md` | SQL and PHP migrations, views, version state |
| `db-migrations-php-objects-transition.md` | moving a project from SQL files to PHP objects |
| `dependent-configuration-and-draft-rows.md` | dependent selects and draft rows |
| `app-customization.md` | everything under `src/app/` |
| `core-upgrade-guide.md` | upgrading a legacy project to the current core |
| `shared-submodule-changes.md` | change log of shared submodule edits |
| `reference-projects.md` | wiring other projects as references |
| `available-modules.md` | optional modules that ship with the framework |
| `deployment.md` | Apache/Nginx, writable paths, sessions, first deploy |

## ai/ — reference and patterns

| Document | Use it for |
|---|---|
| `framework-bootstrap-and-entrypoints.md` | request lifecycle, entry points, path rules |
| `class-autoloading.md` | prefix-to-file mapping and autoload failures |
| `system-initialization-guide.md` | discovering an unfamiliar installation |
| `configuration-reference.md` | config sources and the keys the core reads |
| `users-sessions-and-permissions.md` | sessions, login token, roles, permissions, API tokens |
| `service-layer-and-api-tokens.md` | `/service` hierarchy and bearer auth |
| `ajax-xml-endpoints-pattern.md` | `/get/...` routing and XML endpoints |
| `manager-item-pattern.md` | minimal manager + item |
| `collections-pattern.md` | lazy-loaded collections |
| `database-access-guide.md` | connecting to the DB from tooling |
| `database-query-patterns.md` | joins, calculated fields, subqueries |
| `database-table-and-row.md` | `tblman`, row CRUD, insert/update traps, parameterisation |
| `related-objects-delete-protection.md` | blocking deletes with related rows |
| `mail-templates-and-queue.md` | SMTP, templates, `mail_queue`, sendnext cron |
| `cronjobs-and-jobs.md` | jobs framework, file layout, logs |
| `file-storage-and-uploads.md` | `appdata`, public uploads, extension rules |
| `i18n-and-interface-texts.md` | languages, `lngmsgs`, locales |
| `assets-templates-and-themes.md` | CSS/JS managers, templates, themes, content fragments |
| `html-editor-file-manager.md` | CKEditor/TinyMCE and DevExtreme FileManager |
| `phpdoc-documentation-guide.md` | docblock conventions |
| `php-health-checks.md` | the built-in PHP configuration audit |
| `well-known-oauth-files.md` | `.well-known/` documents for OAuth |
| `mcp-oauth-setup-checklist.md` | mounting MCP over OAuth on a new site |
| `mcp-claude-connector-troubleshooting.md` | OAuth/MCP failures and their fixes |
| `templates/` | `AGENTS.bootstrap.md` and `meralda-agent.config.yml` templates |

### ai/user-interfaces/

| Document | Use it for |
|---|---|
| `base-ui-classes.md` | `basesubuia`, `basesubui`, `dxtbladmin`, `dxtbladminquery` |
| `datagrid.md` | grid quick start, selection, bulk actions, traps |
| `datagrid/datagrid-buttons-pattern.md` | custom grid buttons |
| `jsobj-inputs-pattern.md` | building forms on `mwmod_mw_ui_base_frm` |
| `html-elem-pattern.md` | `mwmod_mw_html_elem` builder |
| `custom-theme.md` | theme activation and CSS overrides |
| `themes/README.md` | theme structure |
| `themes/css-variables-reference.md` | UI2 variables |
| `themes/dark-mode.md` | dark mode |
| `themes/reduced-motion-devextreme-overlay.md` | reduced-motion handling |

## db/ — SQL starting points

`create_db.sql`, `meralda_base_tables.sql`, `initial_user.sql`,
`user_api_tokens.sql`, `oauth.sql`, `migrations/` (numbered core migrations and
their README), `hash_password.py` for seed users.

## Other directories

- `modules/` — notes on optional modules (`digitalsales`, `meraldaX`,
  `meraldaTSX`).
- `ngix/` — Nginx conversion guide, example vhost and includes.
- `jsdoc/` — generated JavaScript reference (`reference/`, `classes/`,
  `populated_reference/`).
- `lng/` — per-language human documentation (`en/`, `es/`).
- `tools/` — test helpers.

## Conventions used by the AI documents

- Every document states what was verified against the source.
- `archivo.php` names and line numbers refer to the Meralda repository
  (`src/mwap`, `src/public_html`), not to this docs repository.
- Each AI document ends with **Rules for agents**: the constraints to apply while
  generating or changing code.

## Rules for agents

1. Start at the reading order above; do not jump straight into UI code without the
   bootstrap and configuration documents.
2. When a document and the source disagree, follow the source and fix the document
   in the same change.
3. Add new documents to this index, in the section they belong to, with a one-line
   "use it for".
4. Keep filenames descriptive and stable; other documents link to them.
5. Do not duplicate a topic: extend the existing document and link to it.
