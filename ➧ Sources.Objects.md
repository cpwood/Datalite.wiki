## Installation

Install the [Datalite.Sources.Objects](https://www.nuget.org/packages/Datalite.Sources.Objects) package from Nuget:

```
dotnet add package Datalite.Sources.Objects
```

## Connection

You must create a connection to a Sqlite database using either the [Microsoft.Data.Sqlite](https://www.nuget.org/packages/Microsoft.Data.Sqlite) or [System.Data.SQLite](https://www.nuget.org/packages/System.Data.SQLite) Nuget packages. 

```csharp
await using var connection = new SqliteConnection("Data Source=:memory:");

await connection
    .Add()
    .FromObjects("TestData", anArrayOfObjects)
    .ExecuteAsync();
```

## Copying data with defined columns

You can specify columns for your destination table manually. Standard [String Value Interpretation Rules](String-Value-Interpretation-Rules) can be applied to the read values before they are stored in columns.

```csharp
await connection
    .Add()
    // Parameters are the table name and an array of object values
    .FromObjects("TestData", anArrayOfObjects)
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
    // Parameters are the table name and an array of object values
    .FromObjects("TestData", anArrayOfObjects)
    // Optional - don't serialize child objects or arrays to string values.
    // Just disregard the values altogether.
    .IgnoreNested()
    // Optional - specify Sqlite indexes
    .AddIndex("id")
    .AddIndex("last_name", "gender")
    .ExecuteAsync();
```

## Known limitations

Objects are serialized to JSON using [Newtonsoft.Json](https://www.newtonsoft.com/json) prior to migration into the destination table. Serialization will be subject to any limitations or issues from that package.
