# Remarks
At the moment **UDO** has compatibility only with the **MySql** server, so you could have a desire to add compatibility with some else one suitable for your development. 

## Why the UDO has not a big list of compatible servers?
The **UDO** is a young and free to use project. For adding new features and extending listed ones the dev team need to have a support.

### Reminder
* Open source initiatives it's not about "working for free". The developers time cost a lot and must be motivated. Open source it's just a distribution model where you provide access to the source and gives to community confidence that your solutions has no a scam.

    If community not interested into support of initiative then the project is not relevant and must be closed.
* The **UDO** has a license that allows using in commercial products without opening the source. So we not claim you to share you commercial secrets to everyone.

## I made my own SQL operator? Why should I share it?
You are using the free project, here is no fees. So you could hold your improvements only for yourself. But is it the good way?

* Open source projects usually have a lack of funds to guarantee a stable work process and regular maintenance. Without community contribution implementation of new features can take monthes or even years.
* If you'll contribute the source code then community will be able to help you with it improvement and bugs hunt. 
* The contribution is a good way to extend your CV.

## How I could support the development?
More about available **OPTIONS** and **BENEFITS** you could find [here](https://github.com/ElbyFross/uniform-data-operator/wiki/Support-of-the-initiative). 

# Getting started
1. Create a new class with formatting as in following example.
2. Inherit it from the `SqlOperator` interface.

#### C#
```
namespace UniformDataOperator.Sql.YourServerName
{
    public class YourServerNameDataOperator : ISqlOperator
    {
    }
}
```
####
>Where `YourServerName` is the name of the server that caring a database.    
>**Example:** `MySqlDataOperator`, `MSSqlServerDataOperator`, etc.

3. Implement all the members declared into the `ISqlOperator` interface. 
The documentation for `ISqlOperator` members available via the local documentation. Use `Documentation.lnk` into the root directory to access it.

## Why `ISQLOperator` should implements exactly that list  of the commands?
The following article clarify purposes of every members group declared by the `ISqlOperator`.

> The project is young so the list of APIs members can be extended in future in case if will be obvious that it's necessary move. Looking forward for a feedback.

### Metadata
The group of API members used for an operator configuration.
* Server adress members group - members that defines the connection params.
* Impersonating members group - members that defines a user for database management.

### Atomic API
The group of API members that provides atomic operations to manual management of data exchange. Those operations can be combined into more complex ones for providing an automatic data exchange, validation etc.
* `Connection` management members group - members that used for control of a current connection between an app and a server.
* `NewCommand` members group - provides a unified `DbCommand` that can be executed via an `Active` SQL data operator.
* `MemberToParameter` - converts a member (field\property) to a data format suitable for a certain SQL server. Returns a unified `DbParameter` that can be used as a part of some `DbCommand`.

### Modifying API
The group of API members for tracking a database modification. Manages the rules of the database check.
* `SqlChecks` members group - manages sql checks during commands execution.
* `ValidateTableMember` - validates a member configs between source and a database instance. inform if the source not compatible with the database.

### Data exchange
* `SetToTable` members group - inserts data from an object to a database. Updates data if object exist.
* `SetToObject` members group - selects some data from the server with auto assembling and handling of an SQL query based on a description.
* `SetToObjects` members group - selects some collection of objects from the server with auto assembling and handling of an SQL query based on a description.

### Recovery API
A `Backup` and `Restore` methods for managing of containers with a database copies.

# Links
### Projects
* [MySqlDataOperator](https://github.com/ElbyFross/uniform-data-operator/tree/master/SQL/MySQL)
### Relative pages
* [ISqlOperator](https://github.com/ElbyFross/uniform-data-operator/wiki/ISqlOperator)
* [SqlOperatorHandler](https://github.com/ElbyFross/uniform-data-operator/wiki/SqlOperatorHandler)