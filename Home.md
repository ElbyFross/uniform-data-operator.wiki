# Welcome to the **Uniform Data Operator** wiki!

The **UDO** is a powerful framework that highly simplify managing of a cross apps data. Moreover using the framework standardize an in-app data architecture and prevents occurring of spaghetti-like data relations on the late stages of development.

The one of the core features is automatization of data exchange between client applications and **SQL** servers.

Still the tend to standardized work process not cause a lack of free space for a developer. A main rule of the **UDO** is never force the developer to use the built-in API as an only way to managing a data, because as an any stantartized API it has a lack of features for uncommon cases. 

# Why you would select the UDO for your project?
## SQL Operator
One of most important features of the **UDO**, that allow bridging of an app with a SQL server and automatization of the common tasks.

#### Automatized features:
* Creation of schemas and tables by table descriptor classes defined into the app.
* Handling of a **SELECT** command.
* Handling of **INSERT** / **UPDATE** commands.

#### Supported SQL servers:
* MySql

> Other servers could become available in future updates sponsored by community or via members contribution. More about how to implement a custom server you can find [here](https://github.com/ElbyFross/uniform-data-operator/wiki/Custom_SqlOperator).

***
Read more about [why that the awesome feature?](https://github.com/ElbyFross/uniform-data-operator/wiki/Why-SQLOperator-so-cool%3F)
***

## Type replacer
A manager that provides a way to develop a **plugin-friendly** handlers that should operate **undefined types** that will provided by plugin DLLs.
Using the manager you could create a bridge between default types provided by core application and new types provided by plugins. 

**Example:** The [Doloro Networking Framework (DNF)](https://github.com/ElbyFross/doloro-networking-framework) use the **TypeReplacer** into the **AuthorityController** queries to provide the way to redefine the default data structures into the projects powered by it. 

The [Datum Point](https://github.com/ElbyFross/datum-point) powered by the **DNF** overrides the default `User` and `BanInfo` classes from the **DNF AuthorityController** by self ones that have new members required to the app purposes.

## Members handler
The **UDO** extends an API of the `MemberInfo` and the `Attribute` classes features via a `MembersHandler` class that provides a lot of new ways to handle attributes and members simplifying development process.

#### Main feature groups:
* Search
* Value management
* Assembly extension

**A case of using:** The API provides you useful features for operating a reflection of a source code that provides you an opportunity to use the source not only like an executable one but as a descritor for an application. 

**Example:** The [WPF Handler](https://github.com/ElbyFross/wpf-handler) has been using the features of the **UDO MembersHandler** for auto-generate a UI based on markups from a user's source. [More about...](https://github.com/ElbyFross/wpf-handler/wiki/UIDescriptor)

## Assemblies handler
A small handler that simplify search and loading of assemblies from user directories.

**Example:** The [WPF Handler](https://github.com/ElbyFross/wpf-handler) and the [Doloro Networking Framework](https://github.com/ElbyFross/doloro-networking-framework) use that handler for loading user plugins.

## Binary features
The framework provides a list of features for handling a binary data.

### Stream handler
One of the core part is the async handler that manage binary streams. It provides auto split data on the packages before streaming and controls them receiving by other client by automatic exchanging of system messeges. That prevent freezing of the app because big data handled by parts.

**Example:** The [Doloro Networking Framework (DNF)](https://github.com/ElbyFross/doloro-networking-framework) use the **StreamHandler** features for exchanging a data between a server and clients.

### Binary handler
Provides an API for converting data from/to a binary format.

### Boyer-Moore algorithm
An API that implements the [Boyer-Moore](https://en.wikipedia.org/wiki/Boyer%E2%80%93Moore_string-search_algorithm) algorithm adapted for binary data. That suitable if you should to find exact fragment into the binary array.

# Getting started
For strat your work with the **UDO** just download the last available release by following [link](https://github.com/ElbyFross/uniform-data-operator/releases). Build the source or unpack build libs.

Would be useful to read articles provided at the **Wiki** to understanding of the framework logic.

## Import
Add a refereces to a following dlls in yout project:
* **UniformDataOperator.dll** - the UDO framework.

Now you can access all the API implemented by the **UDO**.

## Documentation
| Format | Description | Link |
| :---: | --- | :---: |
| Wiki | Contains a description of logic processes into the framework. | You already here. |
| API | An online documentation with API overview. | [Link](https://elbyfross.github.io/udo-docs/) |
| Local | A repository with generated documentation as could be used offline. | [Link](https://github.com/ElbyFross/udo-docs) |

## Tutorials
* [Creating a SQL table descriptor](https://github.com/ElbyFross/uniform-data-operator/wiki/Creating-a-table-descriptor)
* [Implementing a custom SqlOperator](https://github.com/ElbyFross/uniform-data-operator/wiki/Custom-SqlOperator)