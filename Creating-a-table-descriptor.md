# Remarks
That article describes the rules, recommendations and examples.

* A name of the member with defined column attribute could be not the same that defined as the column `title` property.
* Not all types defined by the `DBType` enum is native compatible by a SQL servers. 
> For the **MySql** server data types you should use `MySqlDBTypeOverride` attribute where you'll redefine incompatible `DbType` to compatible `MySqlDbType`. Using that attribute you could define types not represented in common list such as `VARCHAR`, `TINYBLOB`, etc.

# Examples

## Simple table
The following example describes a simple table class. The table instiniated from that descriptor will has a path `exampleSchema.exampleTable` into the connected database.
#### C#
```
[Serializable]
[Table("exampleSchema", "exampleTable")]
public class ExampleTableDescriptor
{
    [Column("id", DbType.Int32)] 
    [IsPrimaryKey] 
    [IsAutoIncrement]
    public int id;

    [Column("stringVar", DbType.String)]
    public string stringVar = "testString";
}
```
The `id` field defined as an integer primary key with an auto incrementing value.

The `stringVar` field is a some string column that can be got by an `id`.

> For the MySqlOperator the string value will defined as a `VARCHAR(45)`. For force using of the different type of column you should override it by using ` MySqlDBTypeOverride` attribute defined for the same member.

## Related tables
In that example will be used 2 tables. The first one will use a column like a foreign key for the second one.

#### C#
```
[Serializable]
[Table("exampleSchema2", "exampleTable")]
public class SQLTableDescriptor1
{
    [Column("pk", DbType.Int32)]
    [IsAutoIncrement]
    [IsPrimaryKey]
    public int pk;

    [Column("intVar", DbType.Int32), Commentary("Test comment")]
    public int intVar;

    [Column("uintVar", DbType.Int32)]
    public uint uintVar = 4;

    [Column("intFK", DbType.Int32)]
    [IsForeignKey("exampleSchema2", "exampleTable2", "fkSourceColumn")]
    public int fk = 4;
}
```
The `fk` member is defined like a foreign key to the `fkSourceColumn` column from the `exampleSchema2.exampleTable2` table.

```
[Serializable]
[Table("exampleSchema2", "exampleTable2")]
public class ExampleTableDescriptor2
{
    [Column("fkSourceColumn", DbType.Int32), IsPrimaryKey]
    public int intFK;

    [Column("stringVar", DbType.String)]
    public string stringVar = "testString";
}
```
The `intFK` member is a **Primary key** for the `exampleTable2` table. It's binded to the `fkSourceColumn` that used as the foreign key into the previous table.

## MySql friendly table
The following example will define the columns and declared the type specially for the `MySql` server.

#### C#
```
using UniformDataOperator.Sql.MySql.Markup;
using UniformDataOperator.Sql.Markup;
using UniformDataOperator.Binary;
using MySql.Data.MySqlClient;
```
Defining the binary column.

Overiding the `DbType.Binary` type defined in the clolumn attrbute by the `MySqlDBTypeOverride` attribute and declaring the column as a `TinyBlob` for the `MySqlDataOperator`.
```
// The member that declares the binary column.
[Column("blobProp", DbType.Binary)]
[MySqlDBTypeOverride(MySqlDbType.TinyBlob)]
public byte[] BlobProp
{
    get
    {
        // Converting object to the binary array.
        return BinaryHandler.ToByteArray(blob);
    }
    set
    {
        // Checking is the value is a binary arrary.
        if(!(value is byte[]))
        {
            // Throwing an exception in case if not.
            throw new InvalidCastException("Blob must be shared as the `byte[]`.");
        }
        // Converting binary data to the object.
        blob = UniformDataOperator.Binary.BinaryHandler.FromByteArray<BlobType>(value);
    }
}

// The member of that will be operated like a Blob object.
public BlobType blob;
```

# Links
### Projects
* [TableDescriptorExamples](https://github.com/ElbyFross/uniform-data-operator/tree/master/Tests/BaseTests/Types)
### Related pages