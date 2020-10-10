The following IoC integration packages are available:

### Microsoft.Extensions.DependencyInjection

Install package [`IbanNet.DependencyInjection.ServiceProvider`](https://github.com/skwasjer/IbanNet.DependencyInjection/blob/master/src/IbanNet.DependencyInjection.ServiceProvider/README.md)

Add IbanNet services:

```csharp
services.AddIbanNet();
```

Or add IbanNet services with configuration:

```csharp
services
    .AddIbanNet(opts => opts
        .UseStrictValidation()
        .UseRegistryProvider(new SwiftRegistryProvider())
        .WithRule<MyCustomRule>()
    );
```

### Autofac

Install package [`IbanNet.DependencyInjection.Autofac`](https://github.com/skwasjer/IbanNet.DependencyInjection/blob/master/src/IbanNet.DependencyInjection.Autofac/README.md)

Register IbanNet services:

```csharp
container.RegisterIbanNet();
```

Or register IbanNet services with configuration:

```csharp
container
    .RegisterIbanNet(opts => opts
        .UseStrictValidation()
        .UseRegistryProvider(new SwiftRegistryProvider())
        .WithRule<MyCustomRule>()
    );
```

## Available services

Both integrations provide the following services:

- `IIbanValidator`
- `IIbanParser`

## Service lifetime

The validator is designed to be used as a singleton, to reduce initialization time required for each indidivual validation. When the validator is first used, it loads the country rules once and for each country code that a validation is executed for, caches the strict rules as well, allowing reuse. This allows higher throughput of validations which is especially beneficial in web API's.

The parser can be used as a transient service, as it will not need to maintain any state.
