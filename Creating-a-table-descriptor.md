# Remarks
That article describes the rules, recommendations and examples.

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
In that example will be used 2 tables. The first one will use a column for the second like a foreign key.

#### C#
```
```

```
```


## MySql friendly table
The following example will define the columns with a types specific to the MySql server only.

#### C#
```
```

# Links
### Projects
### Related pages