## Purpose 

Sometimes, source data stored as strings needs extra manipulation before it can be stored in more strongly-typed columns in Sqlite. 

For example, CosmosDb (a NoSQL JSON-based document database) is unable to store data as a byte array natively: values must be converted to text using Bas64 encoding first. When retrieving that string data, you may want to store it as another type in Sqlite. To accomplish this, a `Column` can have one or more `StringValueInterpretation` rules applied, for example:

```csharp
await connection
    .Add()
    .FromCosmosDb(cosmosConn)
    .FromQuery("SELECT * FROM c", "TestData")
    .WithColumns(
        new Column("id", typeof(int), true),
        new Column("image", typeof(byte[]), true, StringValueInterpretation.Base64)
    )
    .ExecuteAsync();
```

Multiple rules can be combined uising an `|` operator, for example:

```csharp
StringValueInterpretation.LiteralNullIsNull | StringValueInterpretation.Base64
```

## Rule types

| Value               | Meaning                                                      |
| ------------------- | ------------------------------------------------------------ |
| `Default`           | Literal interpretation of the string value with no preprocessing. |
| `EmptyStringIsNull` | Treat an empty string as a null value.                       |
| `LiteralNullIsNull` | Treat the literal string value `"null"` as a null value.     |
| `Base64`            | The string is binary represented as Base64.                  |
| `Hex`               | The string is binary represented as hexadecimal values, for example `0x010AFF` |
| `StripAlpha`        | Alphabetical characters must be stripped before parsing the string as a number. This *excludes* the decimal separator for the current culture and the negative symbol. |
| `LocalDate`         | The source date is in a local format for the current culture and should be converted to ISO 8601 format for storage. |

 