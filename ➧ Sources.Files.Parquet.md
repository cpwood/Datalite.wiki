## Installation

Install the [Datalite.Sources.Files.Parquet](https://www.nuget.org/packages/Datalite.Sources.Files.Parquet) package from Nuget:

```
dotnet add package Datalite.Sources.Files.Parquet
```

## Connection

You must create a connection to a Sqlite database using either the [Microsoft.Data.Sqlite](https://www.nuget.org/packages/Microsoft.Data.Sqlite) or [System.Data.SQLite](https://www.nuget.org/packages/System.Data.SQLite) Nuget packages. 

```csharp
await using var connection = new SqliteConnection("Data Source=:memory:");

await connection
    .Add()
    .FromParquet("/path/to/TestData.parquet")
    .ExecuteAsync();
```

## Copying data 

Column types and their nullability will be deduced automatically based on the Parquet schema.

```csharp
await connection
    .Add()
    .FromParquet("/path/to/TestData.parquet")
    // Optional - specify Sqlite indexes
    .AddIndex("id")
    .AddIndex("last_name", "gender")
    .ExecuteAsync();
```

## Known limitations

 [Parquet.Net](https://github.com/aloneguid/parquet-dotnet) is used to read the Parquet file so any limitations or issues associated with that package will also affect *this* package. For example, columnar encryption is not supported. 
