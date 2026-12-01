# Table and Row Abstraction (`tblman`, `db_tbl`, `db_row`)

> The layer between a manager and SQL: how a table is represented, how rows are
> loaded, inserted and updated, and where the parameterisation happens. Verified
> against `src/mwap/modules/mw/db/{tbl,row,dbman}.php` and `managers`.

## The three objects

| Object | Class | Created by |
|---|---|---|
| table | `mwmod_mw_db_tbl` | `$dbman->get_tbl_manager($name)` or lazily by a manager |
| row | `mwmod_mw_db_row` | `$tbl->get_item($id)`, `insert_item()`, ... |
| raw connection | `mwmod_mw_db_mysqli_dbman` | submanager `db` |

A manager that extends `mwmod_mw_manager_man` exposes the table as
`$man->get_tblman()` and, thanks to the magic property, `$man->tblman`. The
declared type is `mwmod_mw_db_tbl` (see the class docblock in
`manager/man.php`). `$tbl->tbl` is the SQL table name; `$tbl->id_field`
defaults to `id` (`setIDfield()` changes it).

## Loading rows

```php
$man  = $ap->get_submanager("billing")->invoices;   // a manager
$tbl  = $man->get_tblman();

$row  = $tbl->get_item(42);              // null/false if absent
$rows = $tbl->get_all_items();           // keyed by id
$rows = $tbl->get_items_by_sql($sql);    // array of rows
$rows = $tbl->get_items_by_mwQuery($q);  // built query, preferred
$tbl->add_to_preload(42);                // batch several ids...
$tbl->preload();                         // ...then load them in one query
```

Loaded rows are cached inside the table object (`get_item_if_loaded()`,
`get_loaded_items()`). `reload_tbl_flields()` refreshes the column metadata after a
schema change.

## Creating rows

```php
$row = $tbl->insert_item([
    "customer_id" => 7,
    "total"       => 120.50,
    "status"      => "draft",
]);
if (!$row) { /* see $tbl->last_insert_error */ }
```

Variants:

- `insert_item($data)` — `INSERT IGNORE`; returns the loaded row.
- `insert_item_width_id($data)` — same but keeps a supplied id.
- `insert_item_strict($data)` — plain `INSERT`; a duplicate key is an error
  instead of being ignored.
- `get_or_create_item($data)` — returns the cached/loaded row for
  `$data[$id_field]`, otherwise creates it.

Two behaviours that bite:

1. **Unknown keys are silently ignored.** `generate_insert_sql()` only emits
   columns that exist in the table metadata (`getField()`). A typo in a key does
   not fail; it just does not insert.
2. **`INSERT IGNORE` hides constraint failures.** A missing `NOT NULL` value or a
   duplicate unique key produces a discarded row and `last_insert_id() = 0`. Use
   `insert_item_strict()` when the insert must be proven.

## Updating rows

```php
$row->update(["status" => "paid"]);            // strips read-only fields
$row->do_update(["status" => "paid"]);         // no read-only filtering
$row->update_only_listed_fields($data, "status,total");
$row->delete();
```

- `update()` removes fields registered with `$tbl->add_read_only_field()`;
  `do_update()` does not.
- `update_only_listed_fields()` is the safe choice for request data: only the
  named columns can change.
- `delete()` deletes by primary key with `LIMIT 1` (SQL Server uses `TOP (1)`).
- `only_update_if_different` on the table avoids writing unchanged rows.
- `get_data($key)`, `get_isset_data()`, `get_formated_date()`,
  `get_data_as_time()` read from the loaded row without another query.

There are no transaction helpers in `dbman`. If a multi-statement operation must
be atomic, run it through `$db->query()` with explicit SQL and handle rollback
yourself.

## Parameterisation

`useAlwaysParameterizedMode()` decides the path:

| Driver | Returns | Effect |
|---|---|---|
| base `db/dbman.php` | false | string SQL |
| `mysqli/dbman.php` | true | `prepare()` + bound params for insert/update/query |
| `sqlsrv/dbman.php` | true | same |

With parameterised mode, `insert_item()`, `do_update()` and the query builder
produce a `mwmod_mw_db_paramstatement_paramquery` object; `dbman->query()` accepts
either a string or that object. The builder is `mwmod_mw_db_sql_query`
(`$db->new_query()`), with `where`, `order`, `limit`, `group`, `having`,
`select`; `get_sql_or_parameterized_query()` returns whichever form the driver
expects.

Raw SQL is still available:

```php
$db = $ap->get_submanager("db");
$q  = $db->query("select * from x where y = '" . $db->real_escape_string($v) . "'");
while ($d = $db->fetch_assoc($q)) { /* ... */ }
```

Prefer the query object; raw SQL with interpolation is the main source of
injection bugs in this codebase.

## Rules for agents

1. Go through the manager and the table object; do not open a connection per
   request.
2. Use `get_items_by_mwQuery()` for lists and `get_item()` for single rows; both
   reuse the cache and the preload.
3. Validate that every key you pass to `insert_item()` is a real column; unknown
   keys vanish without an error.
4. Use `insert_item_strict()` and `update_only_listed_fields()` on any path fed by
   user input.
5. Never mark a user-supplied column writable just because the UI hides it.
6. When SQL must be raw, build it with the query object or escape every value with
   `real_escape_string()`.
