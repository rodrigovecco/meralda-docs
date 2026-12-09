# DB Writes: Parameterized Statements

> **AI Assistant Guide**: Reference for writing to the database in current Meralda. `real_escape_string()` is **deprecated** and the write path no longer depends on it: every value travels as a bound parameter. Read `architecture-overview.md` first, and `db-migrations.md` if you are changing a schema rather than a row.

---

## The rule in one paragraph

`mwmod_mw_db_dbman::real_escape_string()` is the `mysql_*` shape of the framework: it prepares a string to be quoted as data, by hand, against a connection whose charset it may not even know. As of **2026-12-09** it is deprecated, and no execution path in the framework depends on it. Every INSERT, UPDATE and DELETE builds a `mwmod_mw_db_paramstatement_paramquery` (a SQL string plus an ordered parameter list) and hands it to the driver, which binds. A driver that cannot bind is not degraded into the old mode: it **fails loudly** at the first write.

If you only remember one thing: **a `?` in a rendered statement means "this value is not inlined here"**. Those renderings are for logs and debug screens. They are not executable SQL, and nothing in the framework executes them.

---

## The write builders

Three classes sit beside `mwmod_mw_db_sql_query`, mirroring its shape, and the table manager exposes one factory for each:

| Statement | From a table manager | From a dbman |
| --- | --- | --- |
| SELECT | `$tblman->new_query()` | `$dbman->new_query()` |
| UPDATE | `$tblman->new_update()` | `$dbman->new_update($table)` |
| DELETE | `$tblman->new_delete()` | `$dbman->new_delete($table)` |
| INSERT | `$tblman->new_insert()` | `$dbman->new_insert($table)` |

The table-manager form is preferred: it already knows the table name and the connection.

### INSERT

```php
$insert = $tblman->new_insert();
$insert->add_row(array("code" => "x", "user_id" => 7));
$insert->add_row(array("code" => "y", "user_id" => 7));

$id = $insert->execute();
if ($id === false) {
    // $insert->get_error() carries the driver's own words when it had any.
}
```

- **Columns are decided by the first row.** Every later row must name exactly the same columns, in the same order. A mismatch is refused (`add_row()` answers `false`) rather than repaired: filling a gap with `NULL` writes a row nobody asked for, and reordering silently swaps two values.
- `execute()` answers the new row's id, or `0` when the driver reports success without an auto-increment id (a natural key, or an insert that specified one).
- `count_rows()`, `get_columns()`, `is_ok()` are available for inspection.

### INSERT ... ON DUPLICATE KEY UPDATE (upsert)

```php
$insert = $tblman->new_insert();
$insert->add_row($data);
$insert->on_duplicate_update("updated_at, status");   // or an array
$insert->execute();
```

The SET half carries **column names only** -- `col = VALUES(col)` refers to the value already supplied for this row -- so the placeholders and the parameter list are identical to a plain insert. That is what makes an upsert expressible without spelling the values a second time.

### UPDATE

```php
$update = $tblman->new_update();
$update->set->set_values(array("status" => "active", "updated_at" => $now));
$update->where->add_where_crit("id", $courseId);

$rows = $update->execute();   // affected rows, or false
```

- Two ways in, and they are the same call: `$update->set->add_set($field, $value, $cod)` and `$update->set->set_values($array)`. The array form skips anything that is not a string key or is an array value, and `count_items()` lets a caller notice.
- `is_ok()` demands a table and at least one assignment. It does **not** demand a WHERE: setting a column on every row is a legitimate (if alarming) migration, and the damage is reversible.
- `ORDER BY` and `LIMIT` are available (`$update->order`, `$update->limit`) because MySQL accepts them in an update.

### DELETE

```php
$delete = $tblman->new_delete();
$delete->where->add_where_crit("id", $id);
$rows = $delete->execute();   // deleted rows, or false
```

**A delete without a WHERE is refused**, and that is deliberately different from an update. Emptied rows have no undo statement, and the mistake usually arrives from a variable that was empty rather than from intent. A caller that really means "everything" says so out loud:

```php
$delete->allow_without_where(true);   // this line is the difference between a bug and a decision
```

---

## Reading a table

SELECT keeps its existing shape (`$tblman->new_query()`, `$tblman->get_items_by_sql()`, `$tblman->get_items_by_mwQuery()`), but the same binding rule applies underneath:

- `mwmod_mw_db_sql_query::get_sql_or_parameterized_query()` answers a `paramquery` when `isParameterizedMode()` -- which asks the dbman -- and the string form otherwise. The `get_items_by_mwQuery()` / `get_item_by_mwQuery()` helpers route through it, so a query object handed to them is bound.
- `where` criteria render as `?` in the string form and travel as parameters in the bound form (`mwmod_mw_db_sql_where_wherevalpair::append_to_parameterized_sql()`).
- Passing a hand-built SQL string to `get_items_by_sql()` still works, and is now the one remaining place where a caller is responsible for what is in the statement. Prefer the query object.

---

## Deprecated surface

Everything below is annotated `@deprecated` in the code. Nothing in the framework executes these any more; they exist for readers, for debug screens, and for third-party code that has not migrated yet.

| Member | Why it is deprecated |
| --- | --- |
| `mwmod_mw_db_dbman::real_escape_string()` | The legacy `mysql_*` shape. The base implementation is an empty stub. |
| `mwmod_mw_db_mysqli_dbman::real_escape_string()` | Delegates to `mysqli::real_escape_string()`. Only correct for a value about to be quoted in a string statement. |
| `mwmod_mw_db_sqlsrv_dbman::real_escape_string()` | **Destructive**: it is a `preg_replace` that strips everything outside `[\p{L}\p{N}@_-]`, so a value silently loses characters instead of being quoted. |
| `mwmod_mw_db_sql_abs::real_escape_string()` | Pass-through to the dbman, kept because the SQL base class is where callers look. |
| `mwmod_mw_db_tbl::real_escape_string()`, `mwmod_mw_db_row::real_escape_string()` | Same pass-through, one level up. `users/base/usersmanabs.php` has one too. |
| `mwmod_mw_db_fields_abs::real_escape_string()` | Its no-dbman fallback escapes by hand with `strtr()`, which cannot know the connection charset, and answers a quoted `'NULL'` for a null. Recorded, not repaired: repairing it would make it look safe to call. |
| `mwmod_mw_db_fields_abs::escape_val()`, `mwmod_mw_db_fields_num::escape_val()` | Removed. Their only reader was the DDL default renderer. |
| `mwmod_mw_db_row::generate_update_sql()` / `get_update_sql()` | The unparameterized half. It still builds the text statement, but nothing executes it: `do_update()` refuses to run without binding. |
| `mwmod_mw_db_tbl::getInsertOrUpdateSQL()` | The unparameterized upsert shape. Superseded by `new_insert()->on_duplicate_update()`. |
| `mwmod_mw_db_sql_value_abs::getSQLValueStrQuoted()` | Renders a SQL **literal**, which is the definition of inlining. Still answers `NULL` (when the column allows it) and `''`; anything else throws. |
| `mwmod_mw_db_dbman::useAlwaysParameterizedMode()` | Deprecated **for the `false` answer only**. `mysqli` answers `true` and `sqlsrv` answers `true`; a new driver that answers `false` cannot use the write helpers at all. |

---

## The refusal, and where it lands

`mwmod_mw_db_dbman::require_parameterized_mode($what)` throws. It is called by every helper whose other branch would spell values into the statement text:

- `mwmod_mw_db_tbl::_insert_item()` and `_insert_item_strict()`
- `mwmod_mw_db_row::do_update()`
- `mwmod_mw_db_tbl::insertOrUpdate()` -- which throws **always**, because it has no parameterized sibling at all
- the three builders' `execute()`, before they run

**It cannot fire on the shipped drivers.** `mysqli` answers `useAlwaysParameterizedMode() === true` and `sqlsrv` answers `true` as well, so this is a boundary for the *next* driver, not a behaviour change in today's. That is exactly why it is worth having: the failure lands on whoever adds a driver, at the first write, with the reason in the message -- instead of on a user whose apostrophe broke an INSERT months later.

Two other throws close the remaining holes:

- `mwmod_mw_db_sql_value_abs::getSQLValueStrQuoted()` throws for a real value (null still renders).
- `mwmod_mw_db_row::generate_update_sql()` throws when a value object declares `paramQueryAllowed === false`, because such a value has no bound form and a `?` with no parameter behind it is a broken statement. The only class that turns the flag off is `mwmod_mw_db_sql_value_geo` (when `setAsGeo()` is called), and it is `abstract` -- nothing can instantiate it, so this throw is unreachable today. If geo support comes back, it has to come back as something the driver can bind.

---

## Identifiers are not values

A column or table name cannot be bound -- there is no placeholder in `` `col` = ? ``. The framework handles the two cases separately:

- **`mwmod_mw_db_sql_abs::format_identifier($name)`** quotes a plain `[A-Za-z0-9_]` name with backticks, or with `[...]` when the dbman answers `sqlsrv`. Anything else is treated as an expression the caller composed (`COUNT(*)`, `a + b`) and passed through untouched, because quoting it would break it.
- **`check_str_key_alnum_underscore()`** (on `mw_baseobj`) is the validator for a name that comes from data. Use it instead of escaping:

  ```php
  // users/base/usersmanabs.php -- get_rol_tbl_field()
  if (!$rol = $this->check_str_key_alnum_underscore($rol)) {
      return false;   // a role code with a quote in it is a programming error, not data
  }
  return $this->get_rol_pref() . $rol;   // "rol_admin"
  ```

  Escaping a name was wrong twice over: `real_escape_string()` prepares a string to be quoted **as data**, and a column name never is, so the call could not make the name safe -- it only made it look safe.

- **Schema names in migrations** use the same idea: `mwmod_mw_db_migrations_itemabs::_schema_name()` accepts `[A-Za-z0-9_]+` and answers `""` otherwise. MySQL accepts no placeholder in `SHOW TABLES LIKE ?`, so the choice is to check the name or to guess; checking turns a silent wrong answer into a failed migration.

---

## What a value cannot do: DDL defaults

A prepared statement carries values for **rows**, not for a schema. There is no placeholder in `CREATE TABLE ... DEFAULT ?`, so `mwmod_mw_db_fields_abs::get_quoted_val()` cannot defer the value the way a WHERE clause does -- there is nothing downstream to bind it. It follows the framework's rendering rule instead:

- `NULL`, `1`/`0`, ints and floats render as literals;
- text renders quoted only when it holds no quote, backslash or control character;
- anything else renders as `?`.

A definition containing `DEFAULT ?` is **not executable DDL** -- it means the declaration itself has to change. That is acceptable today because nothing composes these strings into a `CREATE TABLE` (see the note below), so this is a rendering, which is what it was always used for.

---

## Traps recorded while doing this (2026-12-09)

These are the failures that were found and fixed in the same change series, and they are the kind that recur:

1. **Losing a method is silent, not loud.** `mw_baseobj::__call` answers **`false`** for a name the class does not declare, without an error. When `mwmod_mw_db_tbl::fetch_assoc()` was accidentally dropped, every `while ($data = $this->fetch_assoc($query))` loop ran zero iterations: every SELECT returned nothing and every INSERT failed before writing, with no exception and no log line. Keep `fetch_assoc()` declared on any table manager.
2. **`isNull()` was a call to a global function that does not exist.** `getSQLValueStrQuoted()` calls it first, so any value object asking whether it was null would have fataled. It is `is_null()`, with the underscore.
3. **A placeholder written to one half and not the other breaks the row.** The SQL Server branch of `generate_update_sql()` wrote `c=?` into the parameter list for a null without adding a parameter, so placeholders and values did not line up and the row simply did not save. `NULL` is a keyword: it needs neither an escape nor a parameter, and now it is written as `c=NULL` in both halves.
4. **`add_fields_varchar("title")` answered false** in `mwmod_mw_db_tbldef`, because the one-element shortcut read `$items[0]` from an array keyed by column name. `reset($items)` is the fix.
5. **A column definition emitted its name twice** (`` `code` `code`(255) ``) because `get_sql_type_with_size()` started from `get_sql_rel_name()` while the caller already puts the name first.
6. **`tbldef::init()` assigned `$this->tbl`** instead of `$this->tbl_name`.
7. **`mwmod_mw_db_sqlsrv_view` extended `mwmod_mw_db_tbl`** and therefore restated three metadata readers that `mwmod_mw_db_sqlsrv_tbl` already defines. It now extends the sqlsrv table manager and declares only what a view answers differently (`get_current_status()` false, `is_view()` true).

`fields/` and `tbldef.php` still have **no callers** and still cannot emit a `CREATE TABLE`; both headers say so, instead of `//no usado!!!`. Do not assume they are in use because they compile.

---

## Migrating a caller

| Legacy | Now |
| --- | --- |
| `"update t set x='" . $dbman->real_escape_string($v) . "'"` + `exec_update()` | `$tblman->new_update()` + `set_values()` + `where` + `execute()` |
| `"delete from t where id=" . (int)$id` + `exec_delete()` | `$tblman->new_delete()` + `add_where_crit("id", $id)` + `execute()` |
| `"insert into t (...) values ('" . $dbman->real_escape_string($v) . "')"` | `$tblman->new_insert()` + `add_row($data)` + `execute()` |
| `$tblman->insertOrUpdate($data, $keys)` | `$tblman->new_insert()` + `on_duplicate_update($columns)` |
| `$row->get_update_sql($data)` (read) | `$row->do_update($data)` (write) -- the string form is for logs |
| `$tblman->insert_item($data)` / `insert_item_strict($data)` | unchanged; both now bind |
| escaping a **column** name | `format_identifier()`, or `check_str_key_alnum_underscore()` for a name coming from data |

### The one behavioural trap: do not pre-escape

A caller that escapes a value before handing it to `insert_item()`, `do_update()` or a builder now stores the backslashes. The value is bound, so an apostrophe travels intact; `O\'Brien` in the database means the caller escaped something the driver already handled. Remove the `real_escape_string()` call and pass the raw value.

---

## How this was verified

The write builders were exercised against a **stub dbman** (no live connection) rather than by inspection, because the failures above are invisible to a reader:

- the value never appears in the statement text, and the parameter count equals the placeholder count -- including updates with nulls;
- insert parameter order is row-major, update parameter order is sets-then-where;
- a driver answering `useAlwaysParameterizedMode() === false` throws instead of writing;
- delete refuses without a criterion and runs with `allow_without_where(true)`;
- a later insert row naming different columns is refused;
- the DDL renderer inlines what it safely can and answers `?` for the rest, with the definition still readable around it.

If you change any of this, re-run that kind of check. Reading the code is not enough here: every defect found in this series compiled cleanly, and three of them failed silently.

---

## See Also

- [Database Query Patterns](../ai/database-query-patterns.md) -- building SELECTs for datagrids
- [DB Migrations](db-migrations.md) -- schema changes and the `_schema_name()` validator
- [Architecture Overview](architecture-overview.md) -- where `db/` sits in the framework
- [Database Access Guide](../ai/database-access-guide.md) -- connecting to a local development database
