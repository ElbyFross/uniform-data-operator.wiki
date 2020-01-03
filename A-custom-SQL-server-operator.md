# Remarks
At the moment **UDO** has compatibility only with the **MySql** server, so you could have a desire to add compatibility with some else one suitable for your development. 

## Why the UDO has not a big list of compatible servers?
The **UDO** is a young and free to use project. For adding new features and extending listed ones the dev team need to have a support.

### Reminder
* Open source initiatives it's not about "working for free". The developers time cost a lot and must be motivated. Open source it's just a distribution model where you provide access to the source and gives to community confidence that your solutions has no a scam.

    If community not interested into support of initiative then the project is not relevant and must be closed.
* The **UDO** has a license that allows using in commercial products without opening the source. So we not claim you to share you commercial secrets to everyone. Just use ours :-)

## I made my own SQL operator? Why should I share it?
You are using the free project, here is no fees. So you could hold your improvements only for yourself. But is it the good way?

* Open source projects usually have a lack of funds to guarantee a stable work process and regular maintenance. Without community contribution implementation of new features can take monthes or even years.
* If you'll contribute the source code then community will be able to help you with it improvement and bugs hunt. 
* The contribution is a good way to extend your CV.

## How I could support the development?
More about available **options** and **benefits** you could find [here](https://github.com/ElbyFross/uniform-data-operator/wiki/Support-of-the-initiative). 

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
The documentation for `ISqlOperator` members allowed via the local auto-generated documentation by the pass
`YOUR_DIRECTORY/UDO_REPOSITORY/Doxygen/html/d1/dad/interface_uniform_data_operator_1_1_sql_1_1_i_sql_operator.html` 
> Where `YOUR_DIRECTORY` is the directory where stored the GitHub repositories.
> `UDO_REPOSITORY` is a name of the folder with a copy of the UniformDataOperator repository.

## Why `ISQLOperator` should implements exactly that list  of the commands?