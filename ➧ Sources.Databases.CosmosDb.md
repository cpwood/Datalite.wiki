## Installation

Install the [Datalite.Sources.Databases.CosmosDb](https://www.nuget.org/packages/Datalite.Sources.Databases.CosmosDb) package from Nuget:

```
dotnet add package Datalite.Sources.Databases.CosmosDb
```

## Connections

You must create a connection to a Sqlite database using either the [Microsoft.Data.Sqlite](https://www.nuget.org/packages/Microsoft.Data.Sqlite) or [System.Data.SQLite](https://www.nuget.org/packages/System.Data.SQLite) Nuget packages. You will also need the connection details for your CosmosDb account:

```csharp
await using var liteConn = new SqliteConnection("Data Source=:memory:");
var cosmosConn = new CosmosDbConnection(
    "https://localhost:8081", // Cosmos URI
    "C2y6yDjf5/R+ob0N8A7Cgv30VRDJIWEHLM+4QDU5DE2nQ9nDuVTqobD4b8mGGyPMbIZnqyMsEcaGQy67XIw/Jw==",  // Key
    "UnitTests", // Database
    "MyData" // Container
);

await connection
    .Add()
    .FromCosmosDb(cosmosConn)
    .FromQuery("SELECT * FROM c", "TestData")
    .AddIndex("id")
    .ExecuteAsync();
```

## Copying data using a query

A Sqlite table is populated using a SQL query that is executed against the source database:

```csharp
await connection
    .Add()
    .FromCosmosDb(cosmosConn)
    // Parameters are {sql}, {outputTable}
    .FromQuery("SELECT * FROM c", "TestData")
    // Optional - don't serialize JSON objects or arrays to string values.
    // Just disregard the values altogether.
    .IgnoreNested()
    // Optional - specify additional Sqlite indexes
    .AddIndex("id")
    .ExecuteAsync();
```

## Columns

Columns in the Sqlite table are normally created automatically based on the records returned from Cosmos. The first 500 rows returned will be examined to determine the superset of the returned fields and to assess their nullability.

If you'd prefer to control the definition of the output table's columns more closely, you can specify the data types and nullability of the columns manually:

```csharp
await connection
    .Add()
    .FromCosmosDb(cosmosConn)
    .FromQuery("SELECT * FROM c", "TestData")
    .WithColumns(
        new Column("id", typeof(int), true),
        new Column("first_name", typeof(string), true),
        new Column("last_name", typeof(string), true),
        new Column("email", typeof(string), false),
        new Column("gender", typeof(string), true),
        new Column("image", typeof(byte[]), true, StringValueInterpretation.Base64),
        new Column("salary", typeof(decimal), false)
    )
    .ExecuteAsync();
```

Only those columns defined will be created (even if the source CosmosDb document has more fields). The column name must match the corresponding field name in the CosmosDb document.

Standard [String Value Interpretation Rules](./String Value Interpretation Rules.md) can be applied to the columns.

## Indexes

The following column indexes are applied to the Sqlite output table automatically:

* `id`.

Further indexes can be added through `.AddIndex()` calls.

## Known limitations

The following fields are ignored by design and are not included in the Sqlite table:

* `rid`;
* `etag`;
* `self`; and
* `attachments`.