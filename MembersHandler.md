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
The following example demonstrates a searching of members with or without a certain attributes.

#### C#
```
```

## Value management
The following example manages a member's value.

#### C#
```
```

## Assembly extension
The following example generating a runtime member with some new attribute that wasn't defined before compilation.

#### C#
```
```