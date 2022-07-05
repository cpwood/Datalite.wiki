## Installation

Install the [Datalite.Sources.Databases.Sqlite](https://www.nuget.org/packages/Datalite.Sources.Databases.Sqlite) package from Nuget:

```
dotnet add package Datalite.Sources.Databases.Sqlite
```

## Connections

The source and destination connections can either be [Microsoft.Data.Sqlite](https://www.nuget.org/packages/Microsoft.Data.Sqlite) or [System.Data.SQLite](https://www.nuget.org/packages/System.Data.SQLite) connections. Alternatively, you can provide an ADO.NET connection string for the Sqlite database. 

```csharp
var connString = "Data Source=/path/to/MyDb.db";

await using var destConn = new SqdestConnection("Data Source=:memory:");
await using var sourceConn = new SqdestConnection(connString);

// Using a SqdestConnection object
await destConn
    .Add()
    .FromSqlite(sourceConn)
    .FromTable("Foo")
    .ExecuteAsync();

// Using a connection string
await destConn
    .Add()
    .FromSqlite(connString)
    .FromTable("Foo")
    .ExecuteAsync();
```

If passing a connection, the connection doesn't need to be opened beforehand. If the connection is passed in a *non-open* state, the connection will be *closed* after conclusion of the data migration. If the connection is passed in an *opened* state, it will be *left open* at the conclusion of the data migration.

## Copying a single table

```csharp
await destConn
    .Add()
    .FromSqlite(sourceConn)
    // Source table
    .FromTable("TestData")
    // Optional - change the output table name to something different.
    // The default is the source table name.
    .ToTable("MyOutputTable") 
    // Optional - create Sqlite table indexes that are equivalent to the
    // SQL Server primary key, foreign key and indexed fields.
    .WithAutomaticIndexes()
    // Optional - specify additional Sqlite indexes
    .AddIndex("colA", "colB")
    .AddIndex("colC")
    .ExecuteAsync();
```

## Copying multiple tables

You can choose to copy *all* tables or specify a subset.

To copy all tables from all schemas:

```csharp
await destConn
    .Add()
    .FromSqlite(sourceConn)
    // All tables
    .FromTables()
    .WithAutomaticIndexes()
    .ExecuteAsync();
```

To copy a subset of tables:

```csharp
await using var destConn = new SqdestConnection("Data Source=:memory:");

await destConn
    .Add()
    .FromSqlite(sourceConn)
    // Tables Foo and Bar
    .FromTables("Foo", "Bar")
    .WithAutomaticIndexes()
    .ExecuteAsync();
```

## Copying data using a query

Alternatively, a Sqlite table can be populated using a SQL query that is executed against the source database:

```csharp
await destConn
    .Add()
    .FromSqlite(sourceConn)
    // Parameters are {sql}, {outputTable}
    .FromQuery("SELECT id, first_name, last_name, email FROM TestData WHERE Id <= 3", "QueryData")
    // Optional - it is not possible to determine indexes automatically for queries. They
    // must be specified manually.
    .AddIndex("email")
    .ExecuteAsync();
```