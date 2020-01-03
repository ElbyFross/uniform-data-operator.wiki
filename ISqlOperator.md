# Remarks
The interface that must be implemented by an each operator that provides bridge between user and a SQL server API.
Provides the base SQL operations that automate database management on the common tasks level.

* You can get a current active operator via the `SqlOperatorHandler.Active` property.
* An `ISQLOperator` instance bridging the standardized `DbCommand` to the command specified for certain server.

# Example
You could use `MySqlDataOperator` like an example. All steps is commented in the source. Note that the class is split on parts, but that still the one class.

`MySqlDataOperator` it's an `ISqlOperator` specified for work with **MySql** servers.

# Links
* [Source code](https://github.com/ElbyFross/uniform-data-operator/tree/master/SQL/MySQL) of the `MySqlDataOperator`