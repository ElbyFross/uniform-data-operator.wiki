# Remarks
A handler that provides a common API for:
* building formatted parts of **SQL** queries
* handling `ISqlOperator` instances
* handling an query-time **events**
* handling **markup** members

The handler stored into namespace `UniformDataOperator.Sql`.

# 
If you using the framework like a tool and not trying to add new operators then will be enough to know only three points:
* `Active` property contains a current active operator. Use it to access the operator.
* Subscribe on the `SqlErrorOccurred` event to handle occurring errors during your queries. Note that looking for a not existed data also equal to an error.
* `RescanDatabaseStructure` methods scans your markup members and applies them to the database defined into the `Active` operator. Note that normally operator mustn't modify already existing tables to prevent data corruption.

# Links 
### Relative pages
* [ISqlOperator](https://github.com/ElbyFross/uniform-data-operator/wiki/ISqlOperator)
* [Creating a custom SQL server operator](https://github.com/ElbyFross/uniform-data-operator/wiki/A-custom-SQL-server-operator)
