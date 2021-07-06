In Startup.cs when you're configuring dependency injection, utilize the extension method `ScanForAttributeInjection` supplying a list of assemblies for it to scan. The method utilizes the `params` keyword so multiple assemblies can be provided.

```cs
    services.ScanForAttributeInjection(GetType().Assembly);
```