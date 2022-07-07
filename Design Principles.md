## Starting point

Every Datalite series of commands starts with an `Add()` call on Sqlite connection. This can either be a [Microsoft.Data.Sqlite](https://www.nuget.org/packages/Microsoft.Data.Sqlite) connection or [System.Data.SQLite](https://www.nuget.org/packages/System.Data.SQLite) connection. This returns an `AddCommand`. 

```csharp
await using var connection = new SqliteConnection("Data Source=:memory:");

await connection
    .Add()
    ...
```

Source plugins use this `AddCommand` as their jumping-off point using extension methods. For example, the code to achieve *this*:

```csharp
await liteConn
    .Add()
    .FromSqlServer(sqlConn)
    ...
```

is written as:

```csharp
public static DatabaseCommand FromSqlServer(this AddDataCommand adc, SqlConnection sqlConnection)
{
    if (sqlConnection == null)
        throw new DataliteException("A valid SQL Server connection string or SqlConnection object must be provided.");

    var service = new SqlServerService(adc.Connection, sqlConnection);
    var context = new DatabaseDataliteContext(false, ctx => service.ExecuteAsync(ctx));

    return new DatabaseCommand(context);
}
```

## Configuration

The following design principles have been used for configuring a data migration:

1. Configuration must happen in a fluent style.
2. Wherever possible, it must not be possible for a user to make inconsistent or irrelevant choices.
3. The functional code that performs the migration must be kept separate from the configuration code.

To achieve these principles:

1. command classes written to facilitate the fluent style are used to populate configuration values on a context object;
2. using a "builder" approach, a different command object is returned for each different migration approach which offers only the *relevant* configuration options - e.g. there's typically a command object for processing a single source table, another for handling multiple source tables and another to process an SQL query;
3. the actual migration work is performed by a service class.

Returning to the extension method code above:

```csharp
// This class performs the actual data migration work and uses both the Sqlite
// connection (via the AddDataComamnd's "Connection" property) and a SQL Server
// connection object.
var service = new SqlServerService(adc.Connection, sqlConnection);

// This initialises the context will hold all the chosen configuration options
// that the service will use to do its work.
var context = new DatabaseDataliteContext(false, ctx => service.ExecuteAsync(ctx));

// This returns the first tier of command builder, offering the developer three
// choices: to copy a single table, multiple tables or to use an SQL query.
return new DatabaseCommand(context);
```

## Executing the migration

The steps leading to the execution might look like this:

```csharp
await liteConn
    .Add()
    .FromSqlServer(sqlConn)
    .FromTable("Foo")
    .ExecuteAsync();
```

In this case, the `FromTable()` call returns a command builder object. So how do we adhere by the rule that " functional code that performs the migration must be kept separate from the configuration code" when it has an `ExecuteAsync()` method on it?

If you look closely at the setup of the context object in the earlier example:

```csharp
// This initialises the context will hold all the chosen configuration options
// that the service will use to do its work.
var context = new DatabaseDataliteContext(false, ctx => service.ExecuteAsync(ctx));
```

you'll notice that a function is provided as the second parameter in the context's constructor that instructs the service to do its thing. This is the code that must be executed when the developer calls `ExecuteAsync()` on the builder object. The actual `ExecuteAsync()` method on the builder looks like this:

```csharp
public Task ExecuteAsync()
{
    return _context.ExecuteAsync();
}
```

This approach allows us to retain the fluent style of configuration while avoiding functional code (beyond a simple function invocation) in the configuration code.

## Testing approach

Given the Datalite libraries are about moving data from real data sources to a real Sqlite database, an integration-test-first approach has been taken to testing. This is atypical for most software projects, but mocking out a data source or destination for unit tests largely misses the whole point of these libraries.

Therefore, the vast majority of included tests exercise the code against real data sources. Where these sources *aren't* file-based, a Docker container is started to provide an instance of a database server to test against.

That said, unit testing approaches have been used in these cases:

1. Where the data source is server-based but there the available Docker image is too temperamental to use within automated testing. I have found this to be the case for CosmosDb, for example, so a fake Cosmos client class is used to return data from the "server" in its testing.
2. To achieve greater test coverage around non-happy-path scenarios, for example, if somebody tries to call `.FromSqlServer()` passing a null connection object.
3. For the main "Datalite" library which contains utility methods used by all the other libraries.

Service classes are written with dependency injection in mind and the extension methods that act as jumping-off points instantiate those dependencies on the behalf of the developer.

Typical code coverage is around 90% in each Datalite library.
