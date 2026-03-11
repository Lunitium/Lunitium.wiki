# Lunitium Dependency Injection
A fluent and lightweight approach to managing service lifecycles without the usual ceremony. 

## Usage
For use the result of code generation use the extension `AddAddLunitiumDependencies`


```cs
using Lunitium.DependencyInjection.Test.Services.Interfaces;
using Microsoft.Extensions.DependencyInjection;

var builder = new ServiceCollection();
builder.AddLunitiumDependencies();
```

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

### Keyed Service
If you need to register multiple implementations for the same type (or interface) and resolve them by a specific key, you can use the `Key` property. This is equivalent to the **Keyed Services** feature in modern .NET DI.

```cs
using Lunitium.DependencyInjection.Attributes;

namespace Lunitium.DependencyInjection.Test.Services;

[Dependency<IService>(Key = "key")]
public class Service : IService
{   
}
```

### Factory Registration
For more complex scenarios where simple constructor injection isn't enough, you can use the `[DependencyFactory]` attribute. This allows you to define a static method that acts as a factory for your service, giving you full control over how the instance is created via `IServiceProvider`.

```cs
using Lunitium.DependencyInjection.Attributes;
using Lunitium.DependencyInjection.Enums;
using Microsoft.Extensions.DependencyInjection;

namespace Lunitium.DependencyInjection.Test.Services;

[Dependency<IService>(LifeTime.Singleton, Key = "test")]
public class Service(IExternalService service, object? key) : IService
{
    public IExternalService Service { get; } = service;
    public object? Key { get; } = key;

    [DependencyFactory]
    public static Service Factory(IServiceProvider serviceProvider, object? key)
    {
        var externalService = serviceProvider.GetRequiredService<IExternalService>();

        return new Service(externalService, key);
    }
}
```

## Comparison with Native .NET DI

The table below shows how **Lunitium** attributes map to the standard `IServiceCollection` methods:

| Lunitium Attribute | Native ASP.NET Core Equivalent |
| :--- | :--- |
| `[Dependency]` | `services.AddScoped<Service>();` |
| `[Dependency(LifeTime.Transient)]` | `services.AddTransient<Service>();` |
| `[Dependency(LifeTime.Singleton)]` | `services.AddSingleton<Service>();` |
| `[Dependency(Key = 10)]` | `services.AddKeyedScoped<Service>(10);` |
| `[Dependency(LifeTime.Transient, Key = "test")]` | `services.AddKeyedTransient<Service>("test");` |
| `[Dependency(LifeTime.Singleton, Key = Enum.Test)]` | `services.AddKeyedSingleton<Service>(Enum.Test);` |

## Errors

| Rule ID    | Category | Severity | Notes                      |
|------------|----------|----------|----------------------------|
| LUNIDI0001 | Factory  | Error    | More than onde factory     |
| LUNIDI0002 | Factory  | Error    | Not static method          |
| LUNIDI0003 | Factory  | Error    | Many parameters            |
| LUNIDI0004 | Factory  | Error    | Parameter type not allowed |
