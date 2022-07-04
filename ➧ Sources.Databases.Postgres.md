## Installation

Install the [Datalite.Sources.Databases.Postgres](https://www.nuget.org/packages/Datalite.Sources.Databases.Postgres) package from Nuget:

```
dotnet add package Datalite.Sources.Databases.Postgres
```

## Connections

You must create a connection to a Sqlite database using either the [Microsoft.Data.Sqlite](https://www.nuget.org/packages/Microsoft.Data.Sqlite) or [System.Data.SQLite](https://www.nuget.org/packages/System.Data.SQLite) Nuget packages. You can then provide either a `NpgsqlConnection` object (from [Npgsql](https://www.nuget.org/packages/Npgsql)) or a Postgres ADO.NET connection string for the Postgres database. 

```csharp
var connString = "Host=localhost;Username=postgres;Password=t0ps3cr3t!;Database=MyDb";

await using var liteConn = new SqliteConnection("Data Source=:memory:");
await using var sqlConn = new NpgsqlConnection(connString);

// Using a SqlConnection object
await liteConn
    .Add()
    .FromPostgres(sqlConn)
    .FromTable("Foo")
    .ExecuteAsync();

// Using a connection string
await liteConn
    .Add()
    .FromPostgres(connString)
    .FromTable("Foo")
    .ExecuteAsync();
```

If passing a connection, the connection doesn't need to be opened beforehand. If the connection is passed in a *non-open* state, the connection will be *closed* after conclusion of the data migration. If the connection is passed in an *opened* state, it will be *left open* at the conclusion of the data migration.

## Schema and Table names

When specifying schema or table names as parameters, these are **case sensitive**.

## Copying a single table

```csharp
await using var liteConn = new SqliteConnection("Data Source=:memory:");

await liteConn
    .Add()
    .FromPostgres("Host=localhost;Username=postgres;Password=t0ps3cr3t!;Database=MyDb")
    // Assumes the table is in the default "public" schema.
    .FromTable("TestData")
    // Optional - change the output table name to something different.
    // The default is the source table name.
    .ToTable("MyOutputTable") 
    // Optional - create Sqlite table indexes that are equivalent to the
    // Postgres primary key, foreign key and indexed fields.
    .WithAutomaticIndexes()
    // Optional - specify additional Sqlite indexes
    .AddIndex("colA", "colB")
    .AddIndex("colC")
    .ExecuteAsync();
```

If the source table is not part of the default `public` schema, use a `TableIdentifier` when identifying the source table:

```csharp
await using var liteConn = new SqliteConnection("Data Source=:memory:");

await liteConn
    .Add()
    .FromPostgres("Host=localhost;Username=postgres;Password=t0ps3cr3t!;Database=MyDb")
    // Parameters are {schema}, {tableName}.
    .FromTable(new TableIdentifier("FOO", "Bar"))
    .WithAutomaticIndexes()
    .ExecuteAsync();
```

## Copying multiple tables

You can choose to copy *all* tables or specify a subset.

To copy all tables from all schemas:

```csharp
await using var liteConn = new SqliteConnection("Data Source=:memory:");

await liteConn
    .Add()
    .FromPostgres("Host=localhost;Username=postgres;Password=t0ps3cr3t!;Database=MyDb")
    // All tables
    .FromTables()
    .WithAutomaticIndexes()
    .ExecuteAsync();
```

To copy a subset of tables in the `public` schema:

```csharp
await using var liteConn = new SqliteConnection("Data Source=:memory:");

await liteConn
    .Add()
    .FromPostgres("Host=localhost;Username=postgres;Password=t0ps3cr3t!;Database=MyDb")
    // Tables Foo and Bar
    .FromTables("Foo", "Bar")
    .WithAutomaticIndexes()
    .ExecuteAsync();
```

To copy a subset of tables from other or varied schemas:

```csharp
await using var liteConn = new SqliteConnection("Data Source=:memory:");

await liteConn
    .Add()
    .FromPostgres("Host=localhost;Username=postgres;Password=t0ps3cr3t!;Database=MyDb")
    .FromTables(new TableIdentifier("FOO", "Bar"), new TableIdentifier("public", "Foo"))
    .WithAutomaticIndexes()
    .ExecuteAsync();
```

## Copying data using a query

Alternatively, a Sqlite table can be populated using a SQL query that is executed against the source database:

```csharp
await using var liteConn = new SqliteConnection("Data Source=:memory:");

await liteConn
    .Add()
    .FromPostgres("Host=localhost;Username=postgres;Password=t0ps3cr3t!;Database=MyDb")
    // Parameters are {sql}, {outputTable}
    .FromQuery("SELECT id, first_name, last_name, email FROM TestData WHERE Id <= 3", "QueryData")
    // Optional - it is not possible to determine indexes automatically for queries. They
    // must be specified manually.
    .AddIndex("email")
    .ExecuteAsync();
```

## Known limitations

The schema provided to ADO.NET is used to determine column nullability in the destination Sqlite database. The Postgres driver doesn't provide this information, so all columns are created as nullable in Sqlite.