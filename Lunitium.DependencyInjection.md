# Usage

### Scoped Lifetime (Default)

By default, applying the `[Dependency]` attribute registers the class with a Scoped lifetime. This is the recommended approach for most web-based services.
```cs
using Lunitium.DependencyInjection.Attributes;

namespace Lunitium.DependencyInjection.Test.Services;

[Dependency]
public class Service
{   
}
```
### Custom Lifetimes
To define a different lifetime (such as **Transient** or **Singleton**), pass the desired `LifeTime` enum value to the attribute constructor.
```cs
using Lunitium.DependencyInjection.Attributes;
using Lunitium.DependencyInjection.Enums;

namespace Lunitium.DependencyInjection.Test.Services;

[Dependency(LifeTime.Transient)]
public class Service
{   
}
```

### Registering with Interfaces
You can also register a service by its interface. This allows you to inject the interface into your constructors while the library handles the concrete implementation.

```csharp
using Lunitium.DependencyInjection.Attributes;

namespace Lunitium.DependencyInjection.Test.Services;

[Dependency<IService>]
public class Service : IService
{   
}
```

## Comparison with Native .NET DI

The table below shows how **Lunitium** attributes map to the standard `IServiceCollection` methods:

| Lunitium Attribute | Native ASP.NET Core Equivalent |
| :--- | :--- |
| `[Dependency]` | `services.AddScoped<Service>();` |
| `[Dependency(LifeTime.Transient)]` | `services.AddTransient<Service>();` |
| `[Dependency(LifeTime.Singleton)]` | `services.AddSingleton<Service>();` |