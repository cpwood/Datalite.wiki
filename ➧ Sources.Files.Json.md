## Installation

Install the [Datalite.Sources.Files.Json](https://www.nuget.org/packages/Datalite.Sources.Files.Json) package from Nuget:

```
dotnet add package Datalite.Sources.Files.Json
```

## Connection

You must create a connection to a Sqlite database using either the [Microsoft.Data.Sqlite](https://www.nuget.org/packages/Microsoft.Data.Sqlite) or [System.Data.SQLite](https://www.nuget.org/packages/System.Data.SQLite) Nuget packages. 

```csharp
await using var connection = new SqliteConnection("Data Source=:memory:");

await connection
    .Add()
    .FromJson("/path/to/TestData.json")
    .ExecuteAsync();
```

## JSON vs JSONL

Both types of JSON are supported; JSONL will be more memory-efficient to use. Here's an example of the two different formats:

```json
// JSON
[ { "id": 1 }, { "id": 2 }]

// JSONL
{ "id": 1 }
{ "id": 2 }
```

JSON is assumed by default, but JSONL can be used by specifying `true` for the second `FromJson()` parameter:

```csharp
await connection
    .Add()
    // The parameters are {filename}, {jsonl}
    .FromJson("/path/to/TestData.json", true)
    .ExecuteAsync();
```

## Copying data with defined columns

You can specify columns for your destination table manually. Standard [String Value Interpretation Rules](String-Value-Interpretation-Rules) can be applied to the read values before they are stored in columns.

```csharp
await connection
    .Add()
    .FromCsv("/path/to/TestData.json")
    // Defines the output table columns
    .WithColumns(
        new Column("id", typeof(int), true),
        new Column("first_name", typeof(string), true),
        new Column("last_name", typeof(string), true),
        new Column("email", typeof(string), false),
        new Column("gender", typeof(string), true),
    	// The data is stored as Base64 and should be converted to a byte array.
        new Column("image", typeof(byte[]), true, StringValueInterpretation.Base64),
        new Column("salary", typeof(decimal), false)
    )
    // Optional - change the output table name. The default is the
    // filename without the file extension
    .ToTable("MyTable")
    // Optional - specify Sqlite indexes
    .AddIndex("id")
    .AddIndex("last_name", "gender")
    .ExecuteAsync();
```

## Copying data without defined columns

Column types and their nullability will be deduced automatically based on the first 500 records.

```csharp
await connection
    .Add()
    .FromJson("/path/to/TestData.json")
    // Optional - don't serialize JSON objects or arrays to string values.
    // Just disregard the values altogether.
    .IgnoreNested()
    // Optional - specify Sqlite indexes
    .AddIndex("id")
    .AddIndex("last_name", "gender")
    .ExecuteAsync();
```

