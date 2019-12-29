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

* `Table`
* `Column`

### Relations and behavior
* `IsPrimaryKey`
* `IsForeignKey`
* `IsAutoIncrement`
* `IsBinary`
* `IsUnique`

### Value
* `IsNotNull`
* `IsUnsigned`
* `IsZeroFill`
* `IsGenerated`
* `Default`

### Optional
* `Commentary`

### Modifiers
* `DBPathOverride`
* `SetQueryIgnore`

# Example
The following example contains a simple class that will declare the table into a MySql server database.
#### C#
```
```

# Links
### Example projects
### Relative pages
