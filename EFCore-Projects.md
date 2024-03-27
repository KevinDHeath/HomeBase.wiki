See [Entity Framework](https://github.com/KevinDHeath/HomeBase/wiki/Entity-Framework)
for instructions on how to install the .NET EF tools.

## EFCore Data
This folder contains the SQL scripts and data files used to define and populate tables in an existing database.

<table>
<tr><th align="left">Seed data</th><th align="left">Data file</th><th align="left">Import</th><th align="left">SQL script</th></tr>
<tr><td></td><td>Companies.txt</td><td>Flat File</td><td>Scripts/Companies.sql</td></tr>
<tr><td>ISOCountries.json</td><td>ISOCountries.txt</td><td>Data</td><td>Scripts/ISOCountries.sql</td></tr>
<tr><td>Movies.json</td><td>Movies.txt</td><td>Flat File</td><td>Scripts/Movies.sql</td></tr>
<tr><td></td><td>People.txt</td><td>Flat File</td><td>Scripts/People.sql</td>
<tr><td>SuperHeroes.json</td><td>SuperHeroes.txt</td><td>Flat File</td><td>Scripts/SuperHeroes.sql</td></tr>
<tr><td>USPostcodes.json</td><td>USPostcodes.txt</td><td>Flat File</td><td>Scripts/Postcodes.sql</td></tr>
<tr><td>USProvinces.json</td><td>USProvinces.txt</td><td>Flat File</td><td>Scripts/Provinces.sql</td></tr>
</table>

## EFCore.Database.Address
Contains the Address context code to create and populate a database with the necessary tables and indexes for Address data.\
This builds the migrations to update an EFCore SQLite Address database using `Common.Data.SQLite`

<details><summary>Building a database</summary>

> If the database file does not exist it is created in the `Data` subfolder, the default name of the database file is `AddressData.db`\
See [Common.Data.SQLite](Common-Data-Projects#commondatasqlite) for instructions on using a different database file name.

To create the Address database, start a `PowerShell` session and run the following commands:

~~~powershell
cd src/EFCore/Database.Address
dotnet-ef migrations add InitialCreate

dotnet-ef database update   # applies the latest migration
--or--
dotnet-ef migrations remove # removes the latest migration
~~~
The JSON files in the `Data\Seed` folder are used during the create process to automatically seed the data in the tables.

> The following Tasks rely on having [SQLite Studio](https://github.com/pawelsalawa/sqlitestudio/releases)
 v3.4.4 *or higher* installed.

There is a very large flat file in the `Data` sub-folder that contains *all* the US Postcodes, it can be
used to replace the seeded data if necessary. For more information on importing see
[SQLiteStudio Import](https://github.com/pawelsalawa/sqlitestudio/wiki/CsvImport).
> *Important*: The `Postcodes` table must be cleared before importing this file.


Use the following options when importing:
- Data source type: `Flat file (csv)`
- Input file: `[repo location]\src\EFCore\Database.Address\Data`
- Text encoding: `UTF-8`
- Ignore errors: `False`
- First line represents column names: `True`
- Column separator: `\t (tab)`

To test the data has been populated correctly use the following SQL scripts:
```sql
SELECT [County] FROM [Postcodes] WHERE [Province]='FL' GROUP BY [County] ORDER BY [County]
SELECT [City] FROM [Postcodes] WHERE [Province]='FL' AND [County]='seminole' GROUP BY [City] ORDER BY [City]
SELECT [Code] FROM [Postcodes] WHERE [Province]='FL' AND [County]='seminole' AND [City]='lake mary' ORDER BY [Code]
```
---

</details>

## EFCore.Database.Entity
Contains the Entity context code to create and populate a database with the necessary tables and indexes for Entity data.\
This builds the migrations to update an EFCore SQLite Entity database using `Common.Data.SQLite`

<details><summary>Building a database</summary>

> If the database file does not exist it is created in the `Data` subfolder, the default name of the database file is `EntityData.db`\
See [Common.Data.SQLite](Common-Data-Projects#commondatasqlite) for instructions on using a different database file name.

To create the Entity database, start a `PowerShell` session and run the following commands:

~~~powershell
cd src/EFCore/Database.Entity
dotnet-ef migrations add InitialCreate

dotnet-ef database update   # applies the latest migration
-or-
dotnet-ef migrations remove # removes the latest migration
~~~

> The following Tasks rely on having [SQLite Studio](https://github.com/pawelsalawa/sqlitestudio/releases)
 v3.4.4 *or higher* installed.

Because the Company and Person data cannot be automatically seeded due to them having a `owns one` relationship to Address,
the data must be imported directly into the database tables using the tab-delimited files supplied in the `Data` sub-folder.
For more information see [SQLiteStudio Import](https://github.com/pawelsalawa/sqlitestudio/wiki/CsvImport).

Use the following options when importing:
- Data source type: `Flat file (csv)`
- Input file: `[repo location]\src\EFCore\Database.Entity\Data`
- Text encoding: `UTF-8`
- Ignore errors: `False`
- First line represents column names: `True`
- Column separator: `\t (tab)`
- NULL values: `True`

---

</details>

## EFCore.Database.Full
The Full context code to create and populate a database with the necessary tables and indexes for all data.\
This builds the migrations to update an EFCore Sql Server database using `Common.Data.SqlServer`

<details><summary>Populating a database</summary>

> **Important:** The database *must exist* before any migrations are generated, the default name of the database is `EFCommonData`\
See [Common.Data.SqlServer](Common-Data-Projects#commondatasqlserver) for instructions on using a different database name.

To generate a migration, start a `PowerShell` session and run the following commands:
```powershell
cd src/EFCore/Database.Full
dotnet-ef migrations add InitialCreate

dotnet-ef database update   # applies the latest migration
-or-
dotnet-ef migrations remove # removes the latest migration
```
The JSON files in the `Data\Seed` folder are used during the migration process to automatically seed the data in the tables.

> The following Tasks rely on having [SQL Server Management Studio (SSMS)](https://learn.microsoft.com/en-us/sql/ssms/download-sql-server-management-studio-ssms)
 v17.3 *or higher* installed.

Because the Company and Person data cannot be automatically seeded due to them having a `owns one` relationship to Address,
the data must be imported directly into the database tables using the tab-delimited files.

<details><summary>Importing data to a SQL Server database</summary>

If the table doesn't already exist in the target database, create it using the SQL script provided, otherwise clear the contents using:\
```TRUNCATE TABLE [table name];```

---
Use Tasks > Import **Flat File** to load a text file *preserving NULL values* to a new table named *[table name]*_temp\
[Import Flat File to SQL Wizard](https://learn.microsoft.com/en-us/sql/relational-databases/import-export/import-flat-file-wizard)

Make sure that the column data types are set correctly:

Companies:\
  `Address_Postode: nvarchar(20)`\
  `NaicsCode: nvarchar(20)`
 
People:\
  `Address_Postode: nvarchar(20)`

Then copy the data from the generated temporary table to the actual table:\
```INSERT INTO [table name] SELECT * FROM [table name_temp];```

Finally, remove the temporary table\
```DROP TABLE [table name]_temp;```

---
Use Tasks > Import **Data** to load a text file with *no NULL values* directly into the table.\
[SQL Server Import and Export Wizard](https://learn.microsoft.com/en-us/sql/integration-services/import-export-data/import-and-export-data-with-the-sql-server-import-and-export-wizard)
- Data Source: Flat File Source
- Destination: SQL Server Native Client 11.0

</details>

---

</details>

## EFCore RestApi
This ASP.NET REST API exposes the data stored in a Full context database as JSON using the HTTP protocol.\
This depends on an EFCore Sql Server database using `Common.Data.SqlServer`.

The connection string to access the database is stored in `appsettings.json`.

- [Get started with Swashbuckle and ASP.NET Core](https://learn.microsoft.com/en-us/aspnet/core/tutorials/getting-started-with-swashbuckle)
- [Safe storage of app secrets in development in ASP.NET Core](https://learn.microsoft.com/en-us/aspnet/core/security/app-secrets)