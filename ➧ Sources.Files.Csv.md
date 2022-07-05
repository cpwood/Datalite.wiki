## Installation

Install the [Datalite.Sources.Files.Csv](https://www.nuget.org/packages/Datalite.Sources.Files.Csv) package from Nuget:

```
dotnet add package Datalite.Sources.Files.Csv
```

## Connection

You must create a connection to a Sqlite database using either the [Microsoft.Data.Sqlite](https://www.nuget.org/packages/Microsoft.Data.Sqlite) or [System.Data.SQLite](https://www.nuget.org/packages/System.Data.SQLite) Nuget packages. 

```csharp
await using var connection = new SqliteConnection("Data Source=:memory:");

await connection
    .Add()
    .FromCsv("/path/to/TestData.csv")
    .WithOptions(x =>
                 {
                     x.HasHeaderRecord = true;
                 })
    .WithColumns(
        new Column("id", typeof(int), true),
        new Column("first_name", typeof(string), true)
    )
    .AddIndex("id")
    .ExecuteAsync();
```

## CSV Reader Options

This package makes use of [CsvHelper](https://joshclose.github.io/CsvHelper/) to process the CSV file. A `WithOptions()` call allows you to set values on a `CsvConfiguration`  object to configure the reader's behaviour. 
```csharp
await connection
    .Add()
    .FromCsv("/path/to/TestData.csv")
    // Configure CsvConfiguration options
    .WithOptions(x =>
                 {
                     x.HasHeaderRecord = true;
                 })
    .ExecuteAsync();
```

You can see examples of `CsvConfiguration` objects on the CsvHelper [Getting Started](https://joshclose.github.io/CsvHelper/getting-started/#reading-a-csv-file) pages.

## Copying data with defined columns

It is recommended that you specify columns for your destination table manually. Standard [String Value Interpretation Rules](String-Value-Interpretation-Rules) can be applied to the read values before they are stored in columns.

```csharp
await connection
    .Add()
    .FromCsv("/path/to/TestData.csv")
    .WithOptions(x =>
                 {
                     x.HasHeaderRecord = true;
                 })
    // Defines the output table columns
    .WithColumns(
        new Column("id", typeof(int), true),
        new Column("first_name", typeof(string), true),
        new Column("last_name", typeof(string), true),
    	// If the CSV reads the string literal "NULL" from the CSV file, treat it as a NULL value.
        new Column("email", typeof(string), false, StringValueInterpretation.LiteralNullIsNull),
        new Column("gender", typeof(string), true),
    	// The data is stored as 0x01020A0B and should be converted to a byte array.
        new Column("image", typeof(byte[]), true, StringValueInterpretation.Hex),
        new Column("salary", typeof(decimal), false, StringValueInterpretation.LiteralNullIsNull)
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

All values will be read as text values and each output column will be nullable:

```csharp
await connection
    .Add()
    .FromCsv("/path/to/TestData.csv")
    .WithOptions(x =>
                 {
                     x.HasHeaderRecord = true;
                 })
    // Optional - specify Sqlite indexes
    .AddIndex("id")
    .AddIndex("last_name", "gender")
    .ExecuteAsync();
```

