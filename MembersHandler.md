# Remarks
The **UDO** extends an API of the `MemberInfo` and the `Attribute` classes features via a `MembersHandler` class that provides a lot of new ways to handle attributes and members simplifying development process.

#### Main feature groups:
* Search
* Value management
* Assembly extension

**A case of using:** The API provides you useful features for operating a reflection of a source code that provides you an opportunity to use the source not only like an executable one but as a descritor for an application. 

**Example:** The [WPF Handler](https://github.com/ElbyFross/wpf-handler) has been using the features of the **UDO MembersHandler** for auto-generate a UI based on markups from a user's source. [More about...](https://github.com/ElbyFross/wpf-handler/wiki/UIDescriptor)

# Examples
## Search
That example demonstrates a searching of members with or without a certain attributes.

#### C#
```
// The following class has members with defined attributes.
public class ExampleClass
{
    [SomeAttribute1]
    [SomeAttribute2]
    [SomeExcludingAttribute]
    public int a = 10;
    
    [SomeAttribute1]
    public strign b = "abc";
        
    [SomeAttribute2]
    public float c = 4.45f;
}
```
Let's get a members with defined `SomeAttribute1` attribute.
#### C#
```
var members = MembersHandler.FindMembersWithAttribute
                        <SomeAttribute1>(typeof(ExampleClass));
```
The `members` collection will contains `MemberInfo` for the `a` and `b` members.

Now let's excluede from the collection members with the `SomeExcludingAttribute` attribute.
#### C#
```
members = MembersHandler.FindMembersWithoutAttribute
                        <SomeExcludingAttribute>(typeof(ExampleClass));
```
The `members` now contains only the `b` member.

## Value management
The following example manages a member's value.

#### C#
```
// Some class that will be used as data container.
public class ExampleClass2
{
    // The member that will be managed.
    public int a = 42;
}
```
Instantiating the object.
```
var obj = new ExampleClass2();
```

Getting a member info related to the `a` field from the `ExampleClass2`
```
var member = typeof(ExampleClass2).GetMember("a");
```

The following code gets for a value of the `a` field from the instance of the `ExampleClass2` and increments the value with 1.
```
// Receving a value.
var currentValue = MembersHandler.GetValue(obj, member);

// Incrementing the value and applying to the member.
MembersHandler.SetValue(obj, member, currentValue + 1);
```

## Assembly extension
The following example generating a runtime type with a new attribute that wasn't defined before compilation for he base type.

#### C#
```
// Defining a metadata for a new attribute.
var runtimeAttrInfo1 = new MembersHandler.RuntimeAttributeInfo(
         typeof(NewAttribute),
         attrParam1, attrParam2, ..., attrParamN))

// Other attributes description.
var runtimeAttrInfo1 = ...
...
var runtimeAttrInfoN = ...

// Builing a runtime type.
var runtimeType= MembersHandler.AddAttribute(
     "RuntimeAssemblyName",
     typeof(BaseType),
     runtimeAttrInfo1,
     ...,
     runtimeAttrInfoN);
```

* `RuntimeAssemblyName` - set your own name for the runtime built members.
* `BaseType` - type that will be inherited by the new type.
* `NewAttribute` - an attribute's type that will be added to the type's metadata.
* `attrParam1` to `attrParamN` - params that will sent to the attribute constructor.
* `runtimeAttrInfo1` to `runtimeAttrInfoN` - an attribute descriptors for an each new attribute.