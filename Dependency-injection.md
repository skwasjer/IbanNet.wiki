# Dependency injection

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

The `IbanValidator` is thread safe and it is thus recommended to use it as a singleton for best performance.

If your use case however requires different instances of the validator using different options, register it so accordingly using a different lifetime as required (f.ex. scoped, thread scope, etc).

## `Iban` type validator instance

It is important to understand that the `Iban` type by default uses a validator instance from its own static singleton property `Iban.Validator` and not from a DI container.

Thus, when parsing IBAN' with `Iban.Parse()` or `Iban.TryParse()` it is recommended to set it to the same instance as registered in the DI container.

```csharp
serviceCollection.AddSingleton<IIbanValidator>(Iban.Validator);
```

Or instead resolve it from the container:

```csharp
Iban.Validator = serviceProvider.GetRequiredService<IIbanValidator>();
```