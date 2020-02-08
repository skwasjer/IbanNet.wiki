Register the `IbanValidator` as the implementation of service type `IIbanValidator` using your favorite DI provider.

## Registration examples

### Microsoft.Extensions.DependencyInjection

Use the package [`IbanNet.DependencyInjection.ServiceProvider`](https://github.com/skwasjer/IbanNet.DependencyInjection/blob/master/src/IbanNet.DependencyInjection.ServiceProvider/README.md).

```csharp
services.AddIbanNet();
```

### Autofac

Use the package [`IbanNet.DependencyInjection.Autofac`](https://github.com/skwasjer/IbanNet.DependencyInjection/blob/master/src/IbanNet.DependencyInjection.Autofac/README.md).

```csharp
container.RegisterIbanNet();
```
