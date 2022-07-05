## Installation

Install the [Datalite.Sources.Databases.H2](https://www.nuget.org/packages/Datalite.Sources.Databases.H2) package from Nuget:

```
dotnet add package Datalite.Sources.Databases.H2
```

You must also have a [Java Runtime Environment (JRE)]([Java Downloads for All Operating Systems](https://www.java.com/en/download/manual.jsp)) of version 8 or higher installed on your computer. The `java.exe` command must be part of your `PATH` environment variable (which should happen by default with the Java installer).

## Connections

You must create a connection to a Sqlite database using either the [Microsoft.Data.Sqlite](https://www.nuget.org/packages/Microsoft.Data.Sqlite) or [System.Data.SQLite](https://www.nuget.org/packages/System.Data.SQLite) Nuget packages. You then provide connection information using an `H2Connection` object:

```csharp
var connString = "Host=localhost;Username=postgres;Password=t0ps3cr3t!;Database=MyDb";

await using var liteConn = new SqliteConnection("Data Source=:memory:");
var h2Conn = new H2Connection(
    // JDBC connection string. The path to the database
    // file should exclude all file extensions - e.g. mv.db or h2.db.
    "jdbc:h2:/path/to/MyDb", 
    // Username
    "foo", 
    // Password
    "bar", 
    // Optional - defaults to the H2 v2 driver.
    H2Connection.H2Version.Version1);

await connection
    .Add()
    .FromH2(BuildConnection())
    .FromTables()
    .WithAutomaticIndexes()
    .ExecuteAsync();
```

## Schema and Table names

When specifying schema or table names as parameters, these are **case sensitive**.

## Copying a single table

```csharp
await liteConn
    .Add()
    .FromH2(h2Conn)
    // Assumes the table is in the default "PUBLIC" schema.
    .FromTable("TESTDATA")
    // Optional - change the output table name to something different.
    // The default is the source table name.
    .ToTable("MYOUTPUTTABLE") 
    // Optional - create Sqlite table indexes that are equivalent to the
    // H2 primary key, foreign key and indexed fields.
    .WithAutomaticIndexes()
    // Optional - specify additional Sqlite indexes
    .AddIndex("COLA", "COLB")
    .AddIndex("COLC")
    .ExecuteAsync();
```

If the source table is not part of the default `PUBLIC` schema, use a `TableIdentifier` when identifying the source table:

```csharp
await liteConn
    .Add()
    .FromH2(h2Conn)
    // Parameters are {schema}, {tableName}.
    .FromTable(new TableIdentifier("FOO", "BAR"))
    .WithAutomaticIndexes()
    .ExecuteAsync();
```

## Copying multiple tables

You can choose to copy *all* tables or specify a subset.

To copy all tables from all schemas:

```csharp
await liteConn
    .Add()
    .FromH2(h2Conn)
    // All tables
    .FromTables()
    .WithAutomaticIndexes()
    .ExecuteAsync();
```

To copy a subset of tables in the `PUBLIC` schema:

```csharp
await liteConn
    .Add()
    .FromH2(h2Conn)
    // Tables Foo and Bar
    .FromTables("FOO", "BAR")
    .WithAutomaticIndexes()
    .ExecuteAsync();
```

To copy a subset of tables from other or varied schemas:

```csharp
await liteConn
    .Add()
    .FromH2(h2Conn)
    .FromTables(new TableIdentifier("FOO", "Bar"), new TableIdentifier("PUBLIC", "FOO"))
    .WithAutomaticIndexes()
    .ExecuteAsync();
```

## Copying data using a query

Alternatively, a Sqlite table can be populated using a SQL query that is executed against the source database:

```csharp
await liteConn
    .Add()
    .FromH2(h2Conn)
    // Parameters are {sql}, {outputTable}
    .FromQuery("SELECT id, first_name, last_name, email FROM TESTDATA WHERE Id <= 3", "QUERYDATA")
    // Optional - it is not possible to determine indexes automatically for queries. They
    // must be specified manually.
    .AddIndex("email")
    .ExecuteAsync();
```

## Known limitations

The Java-based H2 driver doesn't provide column nullability information for *queries*, so all output columns from a SQL query are created as nullable in Sqlite. 