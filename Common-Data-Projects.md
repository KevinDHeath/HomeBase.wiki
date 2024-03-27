Implements 5 methods of providing data.

## Common.Data.API
Uses a restful API *(Representational State Transfer)* to access data using the Entity Framework provided by Microsoft.
- Caches zip code data
- Can maintain data

## Common.Data.Json
Uses JSON data embedded in the binary file and is therefore not changeable.

## Common.Data.Sql
Uses data directly from SQL Server.\
Uses Microsoft.Data.SqlClient
- Caches zip code data
- Can maintain data

Microsoft SQL Server is a relational database management system (RDBMS). Applications and tools connect to a SQL Server *instance* or *database*, and communicate using Transact-SQL (T-SQL).

- [What is SQL Server?](https://learn.microsoft.com/en-us/sql/sql-server/what-is-sql-server)

## Common.Data.SQLite
Uses the [SQLite EF Core Database Provider](https://learn.microsoft.com/en-us/ef/core/providers/sqlite).\
[SQLite EF Core Database Provider Limitations](https://learn.microsoft.com/en-us/ef/core/providers/sqlite/limitations)\
[SQLite documentation](https://www.sqlite.org/docs.html)

- Caches zip code data
- Can maintain data

SQLite is a C-language library that implements a small, fast, self-contained, high-reliability, full-featured,
SQL database engine.

To use different database file names for an application, change the`appsettings.json` file connection strings and
please make sure to set the `Copy to Output Directory` file property in the project as `Copy if newer`
~~~json
{
  "ConnectionStrings": {
    "AddressDb": "Data Source=C:\\Databases\\usAddressData.db",
    "EntityDb": "Data Source=C:\\Databases\\usEntityData.db"
  }
}
~~~

## Common.Data.SqlServer
Uses the [Microsoft SQL Server EF Core Database Provider](https://learn.microsoft.com/en-us/ef/core/providers/sql-server).

- Caches zip code data
- Can maintain data

To use a different database for an application, change the`appsettings.json` file connection string and
please make sure to set the `Copy to Output Directory` file property in the project as `Copy if newer`
~~~json
{
  "ConnectionStrings": {
    "CommonData": "Server=localhost;Database=usCommonData;TrustServerCertificate=true;MultipleActiveResultSets=true;Integrated Security=SSPI;"
  }
}
~~~
