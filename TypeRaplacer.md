# Remarks
A manager that provides a way to develop a **plugin-friendly** handlers that should operate **undefined types** that will provided by plugin DLLs.
Using the manager you could create a bridge between default types provided by a core application and new types provided via plugins. 

* The API stored into the `UniformDataOperator.AssembliesManagement.Modifiers` namespace.

## Example of using 
The [Doloro Networking Framework (DNF)](https://github.com/ElbyFross/doloro-networking-framework) use the **TypeReplacer** into the **AuthorityController** queries to provide the way to redefine the default data structures into the projects powered by it. 

The [Datum Point](https://github.com/ElbyFross/datum-point) powered by the **DNF** overrides the default `User` and `BanInfo` classes from the **DNF AuthorityController** by self ones that have new members required to the app purposes.

# Examples
## Declaring bridged type
The following example contains two classes.

First one is a some default class whitch Type will be used by an app as default.
#### C#
```
public class SomeDefaultClass
{
   // Some members here.
}
```

A second one is a class that declares the bridge between the `SomeDefaultClass` and itself. After loading such kind class by the `TypeReplacer` it will be available by the `typeof(SomeDefaultClass)` key.
```
[TypeReplacer(typeof(SomeDefaultClass), typeof(OverridingClass), 500)]
public class OverridingClass
{
   // Some members here.
}
```

## Loading types
The following example loading possible DLLs to get bridged types from plugins. Then registrates all bridges via the `TypeReplacer.RescanAssemblies()`.

#### C#
```
// Loading plugins
UniformDataOperator.AssembliesManagement.AssembliesHandler.LoadAssemblies(
      AppDomain.CurrentDomain.BaseDirectory + "plugins\\");

// Looking for replaced types that could be used by handlers.
UniformDataOperator.AssembliesManagement.Modifiers.TypeReplacer.RescanAssemblies();
```
> In that example runtime dlls loading from the `\plugins` folder relative to the app directory.

## Using of bridged types
The followong example contains some class that should support the runtime changable type.
#### C#
```
public class SomeBridgeHandler: IBaseTypeChangable
{
    // A type that will be used in operations.
    public Type OperatingType { get; set; }

    public SomeBridgeHandler()
    {
        // Looking of the new type loaded instead the `SomeDefaultClass`.
        // In case if type not overrided the returns the `SomeDefaultClass`.
        OperatingType = TypeReplacer.GetValidType(typeof(SomeDefaultClass));
    }
}
```
* `IBaseTypeChangable` - implementing of that interface standardize the handlers that has a main type that can be changed.
* `SomeDefaultClass` - is a type that the app using by default in case if it not overridden.

# Links
### Projects
* [Base User](https://github.com/ElbyFross/doloro-networking-framework/blob/master/Addons/AuthorityController/Data/Personal/User.cs) from the [DNF](https://github.com/ElbyFross/doloro-networking-framework)
* [Users handler](https://github.com/ElbyFross/doloro-networking-framework/blob/master/Addons/AuthorityController/Queries/USER_LOGON.cs) from the [DNF](https://github.com/ElbyFross/doloro-networking-framework)
* [Overriding User](https://github.com/ElbyFross/datum-point/blob/master/Core/THB%20Data%20Types/Personality/User.cs) from the [Datum Point](https://github.com/ElbyFross/datum-point)
### Relative pages
* [AssembliesHandler](https://github.com/ElbyFross/uniform-data-operator/wiki/AssembliesHandler)