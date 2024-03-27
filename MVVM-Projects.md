[MVVM WPF References](https://kevindheath.github.io/tech/mvvm-wpf.html)

## MVVM.Core
This provides the Data Stores and View Models for the available entities.

There are multiple options for the data source:
- Api using Entity Framework
- Json embedded files
- SQL database
- SQLite databases *(default)*

The data source is set in the `ServiceProviderHelper` class by changing the `global using` statement.

## MVVM Wpf

The connection strings and endpoints are set in the MVVM.Wpf `appsettings.json` file.

---
- [Master the Basics of MVVM for Building WPF Applications](https://intellitect.com/blog/getting-started-model-view-viewmodel-mvvm-pattern-using-windows-presentation-framework-wpf/)\
[Code examples](https://github.com/Keboo/MaterialDesignInXaml.Examples/tree/master/MVVM)