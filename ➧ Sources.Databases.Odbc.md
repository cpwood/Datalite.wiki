## Installation

Install the [Datalite.Sources.Databases.Odbc](https://www.nuget.org/packages/Datalite.Sources.Databases.Odbc) package from Nuget:

```
dotnet add package Datalite.Sources.Databases.Postgres
```

## Limited scope by design

This package provides *limited* capabilities for copying data from ODBC data sources. You cannot do any of the following with *this* package:

* Copy all tables in a database (without specifying each table manually);
* Discover indexes from a source database table based on its primary key, foreign keys or indexes.

Nevertheless, methods *are* provided for these capabilities. This is because this library has been designed to be open to extensibility. This allows anybody to create a library that inherits the capabilities of *this* library and also provides the above missing capabilities for a specific database platform.

## Connections

You must create a connection to a Sqlite database using either the [Microsoft.Data.Sqlite](https://www.nuget.org/packages/Microsoft.Data.Sqlite) or [System.Data.SQLite](https://www.nuget.org/packages/System.Data.SQLite) Nuget packages. You can then provide either a `OdbcConnection` object (from [System.Data.Odbc](https://www.nuget.org/packages/System.Data.Odbc)) or an ODBC connection string for the source database. 

```csharp
var connString = "Driver={Microsoft Access Driver (*.mdb, *.accdb)};Dbq=MyDb.accdb";

await using var liteConn = new SqliteConnection("Data Source=:memory:");
await using var sqlConn = new OdbcConnection(connString);

// Using an OdbcConnection object
await liteConn
    .Add()
    .FromOdbc(sqlConn)
    .FromTable("Foo")
    .ExecuteAsync();

// Using a connection string
await liteConn
    .Add()
    .FromOdbc(connString)
    .FromTable("Foo")
    .ExecuteAsync();
```

If passing a connection, the connection doesn't need to be opened beforehand. If the connection is passed in a *non-open* state, the connection will be *closed* after conclusion of the data migration. If the connection is passed in an *opened* state, it will be *left open* at the conclusion of the data migration.

## Schema and Table names

When specifying schema or table names as parameters, these may be **case sensitive** depending upon the source database platform's conventions.

## Copying a single table

```csharp
await liteConn
    .Add()
    .FromOdbc(connString)
    // Assumes the table is in the default "public" schema.
    .FromTable("TestData")
    // Optional - change the output table name to something different.
    // The default is the source table name.
    .ToTable("MyOutputTable") 
    // Optional - specify additional Sqlite indexes
    .AddIndex("colA", "colB")
    .AddIndex("colC")
    .ExecuteAsync();
```

If the source table is not part of the source database's default schema, use a `TableIdentifier` when identifying the source table:

```csharp
await liteConn
    .Add()
    .FromOdbc(connString)
    // Parameters are {schema}, {tableName}.
    .FromTable(new TableIdentifier("FOO", "Bar"))
    .ExecuteAsync();
```

## Copying multiple tables

To copy a subset of tables in the database's default schema:

```csharp
await liteConn
    .Add()
    .FromOdbc(connString)
    // Tables Foo and Bar
    .FromTables("FOO", "BAR")
    .WithAutomaticIndexes()
    .ExecuteAsync();
```

To copy a subset of tables from other or varied schemas:

```csharp
await liteConn
    .Add()
    .FromOdbc(connString)
    // Tables FOO.Bar and PUBLIC.FOO
    .FromTables(new TableIdentifier("FOO", "Bar"), new TableIdentifier("PUBLIC", "FOO"))
    .WithAutomaticIndexes()
    .ExecuteAsync();
```

## Copying data using a query

Alternatively, a Sqlite table can be populated using a SQL query that is executed against the source database:

```csharp
await liteConn
    .Add()
    .FromOdbc(connString)
    // Parameters are {sql}, {outputTable}
    .FromQuery("SELECT id, first_name, last_name, email FROM TestData WHERE Id <= 3", "QueryData")
    // Optional - it is not possible to determine indexes automatically for queries. They
    // must be specified manually.
    .AddIndex("email")
    .ExecuteAsync();
```

## Known limitations

The schema provided to ADO.NET is used to determine column nullability in the destination Sqlite database. The ODBC driver doesn't provide this information, so all columns are created as nullable in Sqlite.