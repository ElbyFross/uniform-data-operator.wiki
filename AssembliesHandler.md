# Remarks
A small handler that simplify search and loading of assemblies from user directories.

**Example of using:** The [WPF Handler](https://github.com/ElbyFross/wpf-handler) and the [Doloro Networking Framework](https://github.com/ElbyFross/doloro-networking-framework) use that handler for loading user plugins.

# Example 
The following example will loaded assemblies from the `plugins` directory relative to the app's root.

#### C#
```
// Check direcroties
AssembliesManagement.AssembliesHandler.LoadAssemblies(
    AppDomain.CurrentDomain.BaseDirectory + "plugins\\");
```
Next will called rescaning of assemblies by the `TypeReplacer` to exclude default types and create bridges to new ones in case if exist.
```
// Looking for replaced types that could be used by handlers.
AssembliesManagement.Modifiers.TypeReplacer.RescanAssemblies();
```

# Links
### Projects
* [SessionProvider](https://github.com/ElbyFross/doloro-networking-framework/blob/master/Examples/Servers/SessionProvider/Server.cs) from the [DNF](https://github.com/ElbyFross/doloro-networking-framework)
* [QueriesSeerver](https://github.com/ElbyFross/doloro-networking-framework/blob/master/Examples/Servers/QueriesServer/Server.cs) from the [DNF](https://github.com/ElbyFross/doloro-networking-framework)

### Related pages
* [TypeRaplacer](https://github.com/ElbyFross/uniform-data-operator/wiki/TypeRaplacer)