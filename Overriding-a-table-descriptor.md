# Remarks
A normal situation when some base solutions has a table descriptors and an API to handle them's base features. But the product based on those solutions should has the same descriptors driving for the base ones but with extended of the API and redefining a database paths defined on the base layer.

Such kind of redefinition is provided by the **UDO** via a `DBPathOverride` attribute.

* All the markup attributes that change already defined metadata stored into the `UniformDataOperator.Sql.Markup.Modifiers` namespace.
* `DBPathOverrideAttribute` can be defined only for classes and structures.
* You could define a multiply `DBPathOverride` attributes and bind each to a different type of other marup attributes.
* If the `targetAttribute` value is null then overriding will affect each attribute that has not a binded `DBPathOverrideAttribute`.

# Example

## Using case example
The [Datum Point]() redefines an [User](https://github.com/ElbyFross/doloro-networking-framework/blob/master/Addons/AuthorityController/Data/Personal/User.cs) and [BanInformation](https://github.com/ElbyFross/doloro-networking-framework/blob/master/Addons/AuthorityController/Data/Personal/BanInformation.cs) table descriptors defined by the [DoloroNetworkingFramework](https://github.com/ElbyFross/doloro-networking-framework)'s addon [AutorityControler](https://github.com/ElbyFross/doloro-networking-framework/tree/master/Addons/AuthorityController) by the custom ones ([User](https://github.com/ElbyFross/datum-point/blob/master/Core/THB%20Data%20Types/Personality/User.cs), [BanInformation](https://github.com/ElbyFross/datum-point/blob/master/Core/THB%20Data%20Types/Personality/BanInformation.cs)) that has a members suitable for app's purposes. 

There is added much more properties for user personalization and appending to the corporate infrastructure of an organization using the **Datum Point** ecosystem.

## A code example
In the following example we will declare some base table and then define a derived one that redefine base params.

#### C# 
```
// Defining a new table.
[Table("baseSchemaName", "baseTableName")]
[Serializable]
public class BaseTableDescriptor
{
    // Unique id of this user to allow services access.
    [Column("userid", DbType.Int32), IsPrimaryKey, IsNotNull, IsAutoIncrement(0)]
    [MySqlDBTypeOverride(MySqlDbType.Int32, "INT")]
    public uint id;

    public void DoSomething()
    {
       // Some API feature here.
    }
}
```
In the base table available by the `baseSchemaName.baseTableName` path in a database. There added a single primary key column and some API for handle the stored data.
```
[Serializable]

// Defining a new table.
[Table("newSchemaName", "newTableName")]

// Requiesting type bridging via the `TypeReplacer`.
// The `BaseTableDescriptor` will not be called and 
// the base table will be skiped during the generation time.
[TypeReplacer(typeof(BaseTableDescriptor), typeof(NewTableDescriptor), 500)]

// Overrinding the schema title using into the base table.
[DBPathOverride(schema = "newSchemaName")]
public partial class NewTableDescriptor: BaseTableDescriptor
{
    // Declaring a new column.
    [Column("newMember", System.Data.DbType.String)]

    // Specifying the type for the MySql servers.
    [MySqlDBTypeOverride(MySqlDbType.VarChar, "VARCHAR(100)")]
    public string newStrColumn = null;
}
```
In the new table descriptor we do a several important steps that will emplained next.
1. Inheriting the `BaseTableDescriptor` class by the new one.
2. Defining the new Table attribute with a new path.
3. Excluding the `BaseTableDescriptor` from the handling and addinig the bridge to the new type via the `TypeReplacer`.
4. Overriding the schema's name for the members defined into the base descriptor by adding the `DBPathOverride` attribute with defined `schema` field.
5. Adding new members to the `NewTableDescriptor` class.