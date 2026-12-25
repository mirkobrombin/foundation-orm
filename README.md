# orm

An ORM for Foundation Lang with typed queries, change tracking, and code-first
migrations. Based on [go-wormhole at 2953b1c](https://github.com/fabricatorsltd/go-wormhole/tree/2953b1c0db442d21d20e09615d1cfb48c9540d22).

## Use

Add `orm` to your `foundation.package`.

```text
dependency orm ^0.1.0 registry foundation
```

Each database has its own package: `orm.sqlite`, `orm.postgresql`, `orm.odbc`
and `orm.mongodb`. `orm.tooling` writes and applies migrations.

Save a user and query by a typed field with the in-memory provider.

```foundation
package example

import orm

struct User {
    Age i64
}

fn main() i32 {
    var store = orm.NewMemory()
    const columns = [orm.ColumnDef { Name = "age" Type = .Integer }]
    var row = orm.NewRow()
    row.Set("age", orm.Value { Kind = .Integer Integer = 34 })

    const key = orm.Value { Kind = .Integer Integer = 42 }
    var entries = [orm.Add($key, $row)]
    orm.Save(&store, "users", columns, &entries) else { return 1 }

    const age = orm.Field<User, i64> { Column = "age" }
    var filter = orm.Where(orm.IntegerCondition(orm.Gt($age, 18)))
    const adults = store.Execute("users", &filter, orm.Page { Limit = 10 }) else { return 1 }
    if adults.Len() != 1 return 1
    0
}
```

See [ormdemo](ormdemo/src/main.fn) for mapping Foundation structs with
`Mapper<T>`, editing a tracked entity, and saving its changes.

## Providers

- `orm.sqlite` uses SQLite. `orm.postgresql` uses libpq and supports pgvector.
- `orm.odbc` supports MySQL and SQL Server through unixODBC.
- `orm.mongodb` uses libmongoc and libbson. Transactions require a replica set
  or sharded cluster.

Slipstream WAL compatibility is deferred.

## Migrations

Generate and apply a migration with the SQLite CLI. The example uses two
model snapshots written with `WriteSnapshot` or `WriteIndexedSnapshot`.

```sh
foundationc build ormcli -o orm-bin
./orm-bin migrations add 001_add_label before.json after.json 001_add_label.json
./orm-bin database update app.db --files 001_add_label.json
```

Run `./orm-bin --help` for schema checks, migration scripts, seeding, and
data sync. Use `orm.tooling` to run migrations and seeds with a provider
configured by your application.

## Building

Use Foundation 1.4.14 and install `libsqlite3` for the SQLite adapter.

```sh
foundation test orm
foundation test sqlite
foundation build ormdemo -o ormdemo-bin
./ormdemo-bin
```

## License

MIT.
