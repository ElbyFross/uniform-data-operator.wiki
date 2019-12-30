# Remarks
That article describes the rules, recommendations and examples.

* Not all types defined by the `DBType` enum is native compatible by a SQL servers. 
> For the **MySql** server data types you should use `MySqlDBTypeOverride` attribute where you'll redefine incompatible `DbType` to compatible `MySqlDbType`. Using that attribute you could define types not represented in common list such as `VARCHAR`, `TINYBLOB`, etc.

# Examples

## Simple table
The following example describes a simple table class.
#### C#
```
```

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