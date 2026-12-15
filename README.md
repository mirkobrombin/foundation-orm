# orm

A Foundation Lang ORM with typed queries, change tracking, and code-first migrations.
The port targets [go-wormhole at 2953b1c](https://github.com/fabricatorsltd/go-wormhole/tree/2953b1c0db442d21d20e09615d1cfb48c9540d22).

## Packages

- `orm` contains model mapping, typed query fields, the provider contract, a memory
  provider, snapshot-based change tracking, and code-first migration planning.
- `orm.sqlite` implements the provider and migration store with native SQLite prepared
  statements and transactions.
- `orm.postgresql` uses libpq for PostgreSQL, including live pgvector queries.
- `orm.odbc` uses unixODBC for MySQL and SQL Server.
- `orm.mongodb` uses libmongoc and libbson for BSON documents, sessions, and
  document migrations.
- `ormdemo` is an application that uses the public API to insert, load, edit, and
  save a model, then encode and re-diff its schema snapshot.
- `ormcli` checks live SQLite schemas and generates, scripts, and applies migrations.

## Using the packages

Declare columns with `ColumnDef` and map a model with `Mapper<T>`. Use
`Field<T, V>` to bind a query column to its value type. Lower predicates to
conditions and combine them with `Where`, `And` and `Or`. The provider can
inspect the filter tree. The memory provider supports equality, ordering
comparisons, null checks, offsets and limits.

Load an entry with `FindEntry`, edit it with `EditEntity`, and pass the entries
for that model to `Save`. Use `Track` and `SaveAll` to write entries from several
models in one transaction. A save skips unchanged entries, writes only changed
columns and accepts snapshots and generated keys after commit.
Use `QueryTracked` to attach a result set and `Detach` to stop saving an entry.
`SaveRelated` orders explicitly linked work items and publishes propagated
foreign keys after commit. `PendingSQL` exposes the compiled statements and
ordered bindings for pending work.
On SQLite, call `entry.GuardVersion("version")` to protect updates and deletes
with the loaded integer version. A stale write returns `ConcurrencyConflict`.
For a composite primary key, use `ReadCompositeKey` with the declared columns,
then `AddComposite` or `FindCompositeEntry` before saving.

Use `QueryEntities` for typed filtered reads. `SelectEntities` decodes
structured queries with a mapper for the selected columns. On SQLite,
`Stream` reads rows incrementally through an owned cursor.
`ReadRelated` reads the rows linked to one model and applies the supplied
filter to the related models.

The Foundation APIs use declared model columns, typed mappers and owned
tracking entries. Relationships, query scopes and lifecycle callbacks are
registered explicitly. The source schema generator emits Foundation models
and their column definitions for SQLite and PostgreSQL.

For an embedded value stored across columns, declare its prefixed leaves with
`EmbeddedColumn` and compose its mapper with `WriteEmbedded` and `ReadEmbedded`.

Use `PlanTable` or `PlanIndexedTable` to generate operations from model
definitions. `WriteSnapshot` and `ReadSnapshot` persist the column model for
`PlanSnapshot`. `ApplyMigration` runs the operations and records their ID in the
same transaction supplied by the adapter.
Set a column's `Reference` to include a foreign key when creating a table or
adding the column.
`ReferenceForRelation` and `PlanRelatedTable` build these references from
declared relationships.

On SQLite, use `IntrospectSchema` to read live tables and column definitions.
`IntrospectIndexes` and `IntrospectForeignKeys` expose the index and foreign-key
metadata. Use `DescribeSnapshot`, `DescribeSchema`, and `DetectDrift` to compare
the expected schema against the live database.

## Provider support

The memory provider runs CRUD, filtering, and paging in process. The SQLite
provider also executes SQL projections, joins, aggregates, expressions, and
subqueries, and applies supported DDL with transactional migration history.
Use `Upsert` to insert a row or update selected columns on a specified unique
key conflict.

PostgreSQL, MySQL, MongoDB and SQL Server have native integration suites.
SQL Server CI runs on SQL Server 2022 Developer through FreeTDS. Set
`ORM_SQLSERVER_ODBC` to run the cases against a test database. Slipstream WAL
compatibility is deferred.

MySQL DDL can commit before a later step fails. A failed migration keeps the
previously executed DDL, and the runner records history only after all steps
finish. MongoDB transaction support requires a replica set or sharded cluster.
Document migration scripts use Go's JSON shape and file history. Compound
index keys decoded from that shape use a deterministic name order.

## Database commands

Pass one snapshot file per expected table. The command opens SQLite in
read-only mode and exits with status 1 when it reports drift or cannot check
the database.

```sh
foundationc build ormcli -o orm-bin
./orm-bin database check app.db users.json groups.json
```

Generate Foundation structs and explicit column mappings from a SQLite database
with `./orm-bin database scaffold app.db > models.fn`. Use `Scaffold()` on
the PostgreSQL provider to generate models for its active schema.

Copy shared columns between existing SQLite databases with
`./orm-bin database sync source.db destination.db`. The command matches rows
by the destination primary key and commits each table separately. Use
`SyncDatabase` with SQL providers to select source and destination schemas
programmatically.

Generate SQL for two snapshots of the same table with
`./orm-bin migrations script sqlite before.json after.json`. The dialect can
also be `postgres`, `mysql`, or `sqlserver`.

Apply the plan to SQLite with
`./orm-bin database update app.db 001_add_label before.json after.json`.
SQLite records the ID in the same transaction as the schema change and skips
an ID already recorded.

Save the operations to a migration file and apply one or more files in the
order supplied:

```sh
./orm-bin migrations add 001_add_label before.json after.json 001_add_label.json
./orm-bin database update app.db --files 001_add_label.json
```

Each migration file has its own transaction and history entry.
Generated files store up operations and the down operations the generator can
derive. Down can remove added tables, columns, and indexes. Renames, drops,
and data changes may require an explicit down plan. Read the down plans with
`ReadReversibleMigrationFile` and pass their migration IDs and operations to
`RevertLatestMigration` to revert the latest applied migration.
Use `PlanRawSQL` for an explicit statement that runs in order alongside
generated operations. The project supplies SQL for its selected database.

Diff a whole project with
`./orm-bin migrations add --schema-set 002_schema before-models after-models 002_schema.json`.
Each directory contains one snapshot per table. Include all managed tables in
the target directory, since a missing table generates a drop. Files are read in
name order, and removed tables are dropped in reverse baseline order. Prefix
filenames to put referenced tables before tables that depend on them.
Generate these snapshots with `WriteIndexedSnapshot` to include indexes in the
diff. A snapshot written with `WriteSnapshot` leaves existing indexes alone.

List saved migration IDs, inspect their status in an existing SQLite
database, or render the operations without opening a database:

```sh
./orm-bin migrations list 001_add_label.json
./orm-bin migrations list --database app.db 001_add_label.json
./orm-bin migrations script postgres --files 001_add_label.json
```

For PostgreSQL and SQL Server, add `--idempotent` before `--files` to include
history guards in the generated SQL.

Seed SQLite from a directory of saved model snapshots and a directory of
JSON row arrays. Name seed files after their stored table, such as
`items.json`.

```sh
./orm-bin database seed app.db model-snapshots seeds
```

The command updates rows by primary key and saves the keys it manages in
`seeds/.seed_snapshot.json`. Removing a seed file removes its previously
seeded rows on the next run.

A project using a configured SQL provider can expose the same commands
through `orm.tooling`. Call `UpdateDatabase(&provider, migrationFiles)` with
the migration files in application order, or call
`SeedDatabase(&provider, modelsDirectory, seedsDirectory)` with model
snapshots and seed files. Both return a process exit status. The provider
selects the dialect and owns the transaction and migration lock.

Use `orm-bin nosql-migrations add <name>` and `orm-bin nosql-migrations list` to
generate and inspect document scripts. `WORMHOLE_NOSQL_DIR` selects the script
directory. Pass the MongoDB provider and a `DocumentFileHistory` to
`ApplyDocumentMigrations` to execute the scripts.

## Building

Use Foundation 1.4.14. SQLite builds and tests require `libsqlite3`.

```sh
foundation check .
foundation test orm
foundation test sqlite
foundation build ormdemo -o ormdemo-bin
./ormdemo-bin
```

## License

MIT.
