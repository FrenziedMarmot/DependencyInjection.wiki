In Startup.cs when you're configuring dependency injection, utilize the extension method `ScanForAttributeInjection` supplying a list of assemblies for it to scan. The method utilizes the `params` keyword so multiple assemblies can be provided.

```cs
    services.ScanForAttributeInjection(GetType().Assembly);
```

If you've got a lot of assemblies, or resolving them is complicated, you can implement `IAssemblyProvider` in order to encapsulate logic for defining the scanned assemblies in a dedicated class.

One common method for doing this is to have your dependent assemblies loaded in the current AppDomain. However, using simply `AppDomain.GetAssemblies()` has a problem of pulling all assemblies, including ones you'd never want scanned. To this end, there's the `InjectableAssemblyAttribute`. By default this works in conjunction with `IAssemblyProvider` and will only scan assemblies tagged with that attribute.

Example usage of the attribute:

```cs
[assembly: InjectableAssembly]
```

Example scanner usage, using provided AppDomainAssemblyScanner:
```cs
services.ScanForAttributeInjection(new AppDomainAssemblyScanner(AppDomain.CurrentDomain));
```

In calls utilizing the `IAssemblyProvider` it is possible to disable the filter that exists for `InjectedAssemblyAttribute` by passing `false` to the optional second parameter.