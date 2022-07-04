## Installation

Install the [Datalite.Sources.Databases.SqlServer](https://www.nuget.org/packages/Datalite.Sources.Databases.SqlServer) package from Nuget:

```
dotnet add package Datalite.Sources.Databases.SqlServer
```

## Connections

You must create a connection to a Sqlite database using either the [Microsoft.Data.Sqlite](https://www.nuget.org/packages/Microsoft.Data.Sqlite) or [System.Data.SQLite](https://www.nuget.org/packages/System.Data.SQLite) Nuget packages. You can then provide either a `SqlConnection` object (from [System.Data.SqlClient](https://www.nuget.org/packages/System.Data.SqlClient)) or a SQL Server ADO.NET connection string for the SQL Server database. 

```csharp
var connString = "Persist Security Info=False;User ID=sa;Password=t0ps3cr3t!;Initial Catalog=MyDb;Server=localhost,1433";

await using var liteConn = new SqliteConnection("Data Source=:memory:");
await using var sqlConn = new SqlConnection(connString);

// Using a SqlConnection object
await liteConn
    .Add()
    .FromSqlServer(sqlConn)
    .FromTable("Foo")
    .ExecuteAsync();

// Using a connection string
await liteConn
    .Add()
    .FromSqlServer(connString)
    .FromTable("Foo")
    .ExecuteAsync();
```

If passing a connection, the connection doesn't need to be opened beforehand. If the connection is passed in a *non-open* state, the connection will be *closed* after conclusion of the data migration. If the connection is passed in an *opened* state, it will be *left open* at the conclusion of the data migration.

## Copying a single table

```csharp
await using var liteConn = new SqliteConnection("Data Source=:memory:");

await liteConn
    .Add()
    .FromSqlServer("Persist Security Info=False;User ID=sa;Password=t0ps3cr3t!;Initial Catalog=MyDb;Server=localhost,1433")
    // Assumes the table is in the default "dbo" schema.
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

If the source table is not part of the default `dbo` schema, use a `TableIdentifier` when identifying the source table:

```csharp
await using var liteConn = new SqliteConnection("Data Source=:memory:");

await liteConn
    .Add()
    .FromSqlServer("Persist Security Info=False;User ID=sa;Password=t0ps3cr3t!;Initial Catalog=MyDb;Server=localhost,1433")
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
    .FromSqlServer("Persist Security Info=False;User ID=sa;Password=t0ps3cr3t!;Initial Catalog=MyDb;Server=localhost,1433")
    // All tables
    .FromTables()
    .WithAutomaticIndexes()
    .ExecuteAsync();
```

To copy a subset of tables in the `dbo` schema:

```csharp
await using var liteConn = new SqliteConnection("Data Source=:memory:");

await liteConn
    .Add()
    .FromSqlServer("Persist Security Info=False;User ID=sa;Password=t0ps3cr3t!;Initial Catalog=MyDb;Server=localhost,1433")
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
    .FromSqlServer("Persist Security Info=False;User ID=sa;Password=t0ps3cr3t!;Initial Catalog=MyDb;Server=localhost,1433")
    .FromTables(new TableIdentifier("FOO", "Bar"), new TableIdentifier("dbo", "Foo"))
    .WithAutomaticIndexes()
    .ExecuteAsync();
```

## Copying data using a query

Alternatively, a Sqlite table can be populated using a SQL query that is executed against the source database:

```csharp
await using var liteConn = new SqliteConnection("Data Source=:memory:");

await liteConn
    .Add()
    .FromSqlServer("Persist Security Info=False;User ID=sa;Password=t0ps3cr3t!;Initial Catalog=MyDb;Server=localhost,1433")
    // Parameters are {sql}, {outputTable}
    .FromQuery("SELECT id, first_name, last_name, email FROM TestData WHERE Id <= 3", "QueryData")
    // Optional - it is not possible to determine indexes automatically for queries. They
    // must be specified manually.
    .AddIndex("email")
    .ExecuteAsync();
```