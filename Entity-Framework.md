[Entity Framework Core tools reference](https://learn.microsoft.com/en-us/ef/core/cli/dotnet)

> In Windows explorer select the folder to execute the commands in and press `CTRL+right mouse` button > `Open in Terminal`\
This starts a `PowerShell` session in that folder.

To install or update the [Entity Framework Core tools](https://www.nuget.org/packages/dotnet-ef) package as a global .NET tool
use:
```powershell
dotnet tool list --global
dotnet tool install --global dotnet-ef # installs the latest stable version
--or--
dotnet tool update --global dotnet-ef  # updates to the latest stable version

dotnet-ef # displays the current version
dotnet ef -help
dotnet-ef database --help
dotnet-ef dbcontext --help
dotnet-ef dbcontext scaffold --help
dotnet-ef migrations --help
```
[Design-time DbContext Creation](https://learn.microsoft.com/en-us/ef/core/cli/dbcontext-creation)\
[Using a Separate Migrations Project](https://learn.microsoft.com/en-us/ef/core/managing-schemas/migrations/projects)\
[Understanding Migrations, Snapshots, and Synchronization](https://ardalis.com/entity-framework-core-understanding-migrations-snapshots-synchronization/)

<details><summary>Change Tracking</summary>

```cs
_context.ChangeTracker.DetectChanges()
_context.ChangeTracker.DebugView.LongView // (or ShortView)
```

</details>

<details><summary>Database migration</summary>

[Migrations Overview](https://learn.microsoft.com/en-us/ef/core/managing-schemas/migrations)\
[Creating and Configuring a Model](https://learn.microsoft.com/en-us/ef/core/modeling/)\
[Code First Migrations with an existing database](https://learn.microsoft.com/en-us/ef/ef6/modeling/code-first/migrations/existing-database)\
[Code First Data Annotations](https://learn.microsoft.com/en-us/ef/ef6/modeling/code-first/data-annotations)

You can avoid scaffolding the connection string by using the Name= syntax to read it from configuration - see
[Scaffolding (Reverse Engineering)](https://learn.microsoft.com/en-us/ef/core/managing-schemas/scaffolding)
```powershell
dotnet-ef dbcontext scaffold "Server=localhost;Database=CommonData;Trusted_Connection=true;TrustServerCertificate=true;" Microsoft.EntityFrameworkCore.SqlServer --context-dir Data --output-dir Models
```

</details>

<details><summary>Packages Upgrade</summary>

\
*Entity Framework 8.0.4*

Microsoft.EntityFrameworkCore.Design - *update*
```
Humanizer.Core (>= 2.14.1)
Microsoft.CodeAnalysis.CSharp.Workspaces (>= 4.5.0)
Microsoft.EntityFrameworkCore.Relational (>= 8.0.4)
Microsoft.Extensions.DependencyModel (>= 8.0.0)
Mono.TextTemplating (>= 2.2.1)
| System.CodeDom (>= 5.0.0)
```

Microsoft.EntityFrameworkCore.Relational
```
Microsoft.EntityFrameworkCore (>= 8.0.4)
Microsoft.Extensions.Configuration.Abstractions (>= 8.0.0)
```

Microsoft.EntityFrameworkCore
```
Microsoft.EntityFrameworkCore.Abstractions (>= 8.0.4)
Microsoft.EntityFrameworkCore.Analyzers (>= 8.0.4)
Microsoft.Extensions.Caching.Memory (>= 8.0.0)
Microsoft.Extensions.Logging (>= 8.0.0)
```

Microsoft.EntityFrameworkCore.Tools - *update*
```
Microsoft.EntityFrameworkCore.Design (>= 8.0.4)
```

Microsoft.EntityFrameworkCore.Sqlite - *update*
```
Microsoft.EntityFrameworkCore.Sqlite.Core (>= 8.0.4)
SQLitePCLRaw.bundle_e_sqlite3 (>= 2.1.6)
```
Microsoft.EntityFrameworkCore.Sqlite.Core
```
Microsoft.Data.Sqlite.Core (>= 8.0.4)
| SQLitePCLRaw.core (>= 2.1.6)
Microsoft.EntityFrameworkCore.Relational (>= 8.0.4)
Microsoft.Extensions.DependencyModel (>= 8.0.0)
```

Microsoft.EntityFrameworkCore.SqlServer - *update*
```
Microsoft.Data.SqlClient (>= 5.1.5)
| Azure.Identity (>= 1.10.3)
| Microsoft.Data.SqlClient.SNI.runtime (>= 5.2.0)
| Microsoft.Identity.Client (>= 4.56.0)
| Microsoft.IdentityModel.JsonWebTokens (>= 6.35.0)
| Microsoft.IdentityModel.Protocols.OpenIdConnect (>= 6.35.0)
| Microsoft.SqlServer.Server (>= 1.0.0)
| System.Configuration.ConfigurationManager (>= 8.0.0)
| System.Runtime.Caching (>= 8.0.0)
Microsoft.EntityFrameworkCore.Relational (>= 8.0.4)
```

*Dependencies:*
```
Microsoft.CodeAnalysis.CSharp.Workspaces (>= 4.5.0)
| Humanizer.Core (>= 2.14.1)
| Microsoft.CodeAnalysis.Common (= 4.9.2)
| | Microsoft.CodeAnalysis.Analyzers (>= 3.3.4)
| | System.Collections.Immutable (>= 8.0.0)
| | System.Reflection.Metadata (>= 8.0.0)
| |  System.Collections.Immutable (>= 8.0.0)
| | System.Runtime.CompilerServices.Unsafe (>= 6.0.0)
| Microsoft.CodeAnalysis.CSharp (= 4.9.2)
| Microsoft.CodeAnalysis.Workspaces.Common (= 4.9.2)
| | Microsoft.CodeAnalysis.Common (= 4.9.2)
| | | Microsoft.CodeAnalysis.Analyzers (>= 3.3.4)
| | | System.Collections.Immutable (>= 8.0.0)
| | | System.Reflection.Metadata (>= 8.0.0)
| | | System.Runtime.CompilerServices.Unsafe (>= 6.0.0)

Microsoft.Extensions.Caching.Memory (>= 8.0.0)
| Microsoft.Extensions.Caching.Abstractions (>= 8.0.0)
| Microsoft.Extensions.DependencyInjection.Abstractions (>= 8.0.0)
| Microsoft.Extensions.Logging.Abstractions (>= 8.0.0)
| Microsoft.Extensions.Options (>= 8.0.0)
| Microsoft.Extensions.Primitives (>= 8.0.0)

Microsoft.Extensions.Configuration.Abstractions (>= 8.0.0)
| Microsoft.Extensions.Primitives (>= 8.0.0)

Microsoft.Extensions.DependencyModel
| System.Text.Encodings.Web (>= 8.0.0)
| System.Text.Json (>= 8.0.0)

Microsoft.Extensions.Logging (>= 8.0.0)
| Microsoft.Extensions.DependencyInjection (>= 8.0.0)
| Microsoft.Extensions.Logging.Abstractions (>= 8.0.0)
| Microsoft.Extensions.Options (>= 8.0.0)

SQLitePCLRaw.bundle_e_sqlite3 (>= 2.1.6)
| SQLitePCLRaw.lib.e_sqlite3 (>= 2.1.8)
| SQLitePCLRaw.provider.e_sqlite3 (>= 2.1.8)
| | SQLitePCLRaw.core (>= 2.1.6)
| | | System.Memory (>= 4.5.3)
```

</details>