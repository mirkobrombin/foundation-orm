# orm

An ORM for Foundation Lang based on [go-wormhole](https://github.com/fabricatorsltd/go-wormhole).

## Packages

- `orm` contains model mapping, typed query fields, the provider contract, a memory
  provider, snapshot-based change tracking, and code-first migration planning.
- `orm.sqlite` implements the provider and migration store with native SQLite prepared
  statements and transactions.
- `ormdemo` is an application that uses the public API to insert, load, edit, and
  save a model, then encode and re-diff its schema snapshot.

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

Use `PlanTable` or `PlanIndexedTable` to generate operations from model
definitions. `WriteSnapshot` and `ReadSnapshot` persist the column model for
`PlanSnapshot`. `ApplyMigration` runs the operations and records their ID in the
same transaction supplied by the adapter.

On SQLite, use `IntrospectSchema` to read live tables and column definitions.
`IntrospectIndexes` and `IntrospectForeignKeys` expose the index and foreign-key
metadata used to compare a live database against model definitions.

## Differences from go-wormhole

- Mapping and tracked edits are explicit Foundation calls. Go's reflection,
  struct tags, and pointer-based field discovery have no direct counterpart here.
- `SaveAll` applies changes in the caller's order. A memory provider owns one
  active transaction and rejects duplicate explicit keys.
  Equality uses typed values. Rows support null, integers, floats, text, booleans
  and binary values.
- The memory query path supports filtering and paging. The SQL compiler emits
  bound predicates, joins, projections, groups, aggregates, CASE, COALESCE, JSON paths,
  set operations and subqueries. PostgreSQL vector ordering is rendered as bound pgvector SQL.
  Native execution currently covers SQLite. Other providers and remaining operators
  are tracked against the complete Go reference.
- Snapshots store column definitions in a versioned Foundation format. Index planning uses
  both index definitions explicitly. SQLite applies supported DDL with transactional history.
  Rebuilding SQLite tables for incompatible alterations and implementing the other engine
  migration stores remain open.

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
