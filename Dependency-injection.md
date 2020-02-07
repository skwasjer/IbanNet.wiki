Register the `IbanValidator` as the implementation of service type `IIbanValidator` using your favorite DI provider.

## Registration examples

### Microsoft.Extensions.DependencyInjection

```csharp
services.AddSingleton<IIbanValidator, IbanValidator>();
```

### Autofac

```csharp
builder
    .RegisterType<IbanValidator>()
    .As<IIbanValidator>()
    .SingleInstance();
```

### NInject

```csharp
kernel
    .Bind<IIbanValidator>()
    .To<IbanValidator>()
    .InSingletonScope();
```

## Thread safety / singleton

The `IbanValidator` is thread safe and it is thus recommended to use it as a singleton for best performance, due to some overhead (initializing the registry and validation rules).

If your use case however requires different instances of the validator using different options, register it so accordingly using a different lifetime as required (f.ex. scoped, thread scope, etc).
