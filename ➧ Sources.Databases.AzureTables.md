## Installation

Install the [Datalite.Sources.Databases.AzureTables](https://www.nuget.org/packages/Datalite.Sources.Databases.AzureTables) package from Nuget:

```
dotnet add package Datalite.Sources.Databases.AzureTables
```

## Connections

You must create a connection to a Sqlite database using either the [Microsoft.Data.Sqlite](https://www.nuget.org/packages/Microsoft.Data.Sqlite) or [System.Data.SQLite](https://www.nuget.org/packages/System.Data.SQLite) Nuget packages. You will also need the connection string for your storage account:

```csharp
var connString = "DefaultEndpointsProtocol=http;AccountName=devstoreaccount1;AccountKey=Eby8vdM02xNOcqFlqUwJPLlmEtlCDXJ1OUzFT50uSRZ6IFsuFq2UVErCz4I6tq/K1SZFPTOtr/KBHBeksoGMGw==;TableEndpoint=http://localhost:10002/devstoreaccount1";

await using var liteConn = new SqliteConnection("Data Source=:memory:");

await liteConn
    .Add()
    .FromAzureTables(connString)
    .FromTable("Foo")
    .ExecuteAsync();
```

## Copying a single table

```csharp
await liteConn
    .Add()
    .FromAzureTables(connString)
    .FromTable("Foo")
    // Optional - change the output table name to something different.
    // The default is the source table name.
    .ToTable("MyOutputTable") 
    // Optional - filter on rows.
	.WithFilter("id < 4")
    // Optional - specify additional Sqlite indexes
    .AddIndex("colA", "colB")
    .AddIndex("colC")
    .ExecuteAsync();
```

The syntax for filter expressions is defined in [Microsoft's documentation](https://docs.microsoft.com/en-us/visualstudio/azure/vs-azure-tools-table-designer-construct-filter-strings?view=vs-2022).

## Copying multiple tables

You can choose to copy *all* tables or specify a subset.

To copy all tables from all schemas:

```csharp
await liteConn
    .Add()
    .FromAzureTables(connString)
    // All tables
    .FromTables()
    .ExecuteAsync();
```

To copy a subset of tables:

```csharp
await liteConn
    .Add()
    .FromAzureTables(connString)
    // Tables Foo and Bar
    .FromTables("Foo", "Bar")
    .ExecuteAsync();
```

## Columns

Columns in the Sqlite table are normally created automatically based on the source table from Azure. In this mode, and since column definitions can vary from row to row in a table, all columns apart from the `PartitionKey` and `RowKey` are created as nullable in Sqlite.

If you'd prefer to control the definition of the output table's columns more closely, you can specify the data types and nullability of the columns manually:

```csharp
await connection
    .Add()
    .FromAzureTables(connString)
    .FromTable("Foo")
    .WithColumns(
        new Column("PartitionKey", typeof(string), true),
        new Column("RowKey", typeof(string), true),
        new Column("Timestamp", typeof(string), true),
    	new Column("Name", typeof(string), true)
    )
    .ExecuteAsync();
```

Only those columns defined will be created (even if the source Azure table has more columns). The column name must match the corresponding field name in the Azure table.

Standard [String Value Interpretation Rules](./String Value Interpretation Rules.md) can be applied to the columns.

## Indexes

The following column indexes are applied to the Sqlite output table automatically:

* `PartitionKey` (alone); and
* `PartitionKey` and `RowKey` (together).

Further indexes can be added through `.AddIndex()` calls.