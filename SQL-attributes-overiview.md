# Remarks 
Data description with **UniformDataOperator (UDO)** based on attributes definition for members of classes describing a database tables.

* `UniformDataOperator.Sql.Markup` is the base namespace for all markup attributes. Follow that rule if you developing custom ones.
* `UniformDataOperator.Sql.Markup.Modifiers` is the namespace for all attributes that modifying the default markup. 

#
* For defining a **table** class or structure will enough to add a `Table` attribute to it and define a **schema** and **table** names.
* For defining a **column** a member must has a defined `Column` attribute. A column also can has additive attributes that define other properties. More about read in articles dedicated to each.

## Why does it work the way it works?
Sure almost an every engineer can offer a their way how to describe a data. Unfortunately the framework must implement only a one and it was selected.

During a development of the **UDO** among different conceptions for describing data properties was selected an option where all members meta data will defines via the attributes. That way considered as easier for understand, faster for development of new and modifiyng of already existed applications, and as the one that provides clear and readable source.
Also the way allow to use features relative to usual attributes that making it enough flexible.

#
The following block highlights some different conceptions that was rejected. There is noted only the global ones.

### The **ECS** pattern aritecture for descriptors
#### Cons:
1. Most of developers not used to that pattern. Ramping up will require gaining new knowledge.
2. The way is too complicated engineering process for that task.
#### Pros:
1. Most flexible and powerful architecture for such kind of tasks.
### Markup via text files
#### Cons:
1. Low stability. A descripting data could be corrupted by a small mistake that can't be highlighted by an editor.
2. The technology not require access of non engineer staff, so there is no requirements for simplifying descriptors.
3. Require development of the parser for that pseudo language for markup. 
#### Pros:
1. Easier conception for understanding by low qualified staff or the staff from non-engineer departments.
2. Modifying not require change of the source code.

# Overview 
A following article describes a case of using for each attribute.

### Path defining
The following attributes basically define a directory of members into the connected database.

* `Table` - an attribute that causes auto-generation of a table on the SQL server based on members declared in the relative class or structure.
* `Column`- describes column metadata that will be added to server database.

### Relations and behavior
* `IsPrimaryKey` - defines if the column value is a primary key for access a row.
* `IsForeignKey` - defines a reference to the column value from some other table.
* `IsAutoIncrement` - is value of this column would incremented relative to previous one during init. Could be defined ony for `int` fields and properties.
* `IsBinary` - is data would stored in binary format.
* `IsUnique` - is a value must be unique for the column. 

### Value
* `IsNotNull`- is value always not null.
* `IsUnsigned` - is value can't has a sign. Available only for integer members.
* `IsZeroFill` - is value would be filled by zero by default? Only for numerical columns. If you sure that the value can't be negative enable it to reduce allocating memory.
* `IsGenerated` - if true value will generated computed by expression. Define the expression in the `Default` attribute instead just a value. Has two modes: **Virtual** and **Stored**. If defined the virtual mode then the value will not be stored into the database and will computing during each call.
* `Default` - defines a default value of the column. In case if the column is generated then contains an expression for the value computing.

### Optional
* `Commentary` - some commentary that will be added to the column or table during generation process.

### Modifiers
* `DBPathOverride` - overrides a path of member into the database for attributes that looking for this attribute. Can be defined only for a classes or structures.
* `SetQueryIgnore` - can be defined to ignore of writing this value during set-like queries to server.

# Links
### Example projects
* [Example table descriptor](https://github.com/ElbyFross/uniform-data-operator/blob/master/Tests/BaseTests/Types/TableType.cs)
### Relative pages
