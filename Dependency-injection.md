The integration packages register IbanNet services and let you add registry providers and validation rules through the container.

### Microsoft.Extensions.DependencyInjection

Install package [`IbanNet.DependencyInjection.ServiceProvider`](https://www.nuget.org/packages/IbanNet.DependencyInjection.ServiceProvider/)

Register the default services, then register any custom providers or rules. They may be registered before or after `AddIbanNet()`, but must be registered before the registry or validator is first resolved:

```csharp
services.AddIbanNet();
services.AddSingleton<IIbanRegistryProvider, PreferredRegistryProvider>();
services.AddSingleton<IIbanRegistryProvider, AdditionalRegistryProvider>();
services.AddSingleton<IIbanValidationRule, MyCustomRule>();
```

Providers are combined in registration order; the first provider wins if country codes overlap. Built-in validation rules run before custom rules, which are also used in registration order. If no direct registry or provider is configured, `SwiftRegistryProvider` is used as the fallback. Registering any provider disables that fallback. `WikipediaRegistryProvider` is available but its data does not conform to the official specification.

Register a direct registry before `AddIbanNet()`:

```csharp
services.AddSingleton<IIbanRegistry, MyCustomRegistry>();
services.AddIbanNet();
```

A direct registry is exclusive with provider registrations and any other direct registry; the integration throws `InvalidOperationException` for conflicts it can observe. A registry added after `AddIbanNet()` becomes the last Microsoft DI registration and can bypass conflict validation and current-registry synchronization.[^current-registry]

### Autofac

Install package [`IbanNet.DependencyInjection.Autofac`](https://www.nuget.org/packages/IbanNet.DependencyInjection.Autofac/)

Register IbanNet services, then register any custom providers and rules before the container is built or services are resolved:

```csharp
container.RegisterIbanNet();
container.RegisterType<PreferredRegistryProvider>().As<IIbanRegistryProvider>();
container.RegisterType<AdditionalRegistryProvider>().As<IIbanRegistryProvider>();
container.RegisterType<MyCustomRule>().As<IIbanValidationRule>();
```

Provider and rule ordering follows Autofac registration order. The first provider wins for duplicate country codes; built-in validation rules run before custom rules. With no direct registry or provider, IbanNet uses `SwiftRegistryProvider` as the fallback. Registering any provider disables that fallback. `WikipediaRegistryProvider` is available but its data does not conform to the official specification.

Autofac supports direct registries on either side of `RegisterIbanNet()`; its activation hook validates that a direct registry is not combined with providers or another direct registry.

## Available services

Both integrations register these services as singletons by default:

- [`IIbanValidator`](./Validating-an-IBAN)
- [`IIbanParser`](./Parsing)
- [`IIbanRegistry`](./Options)
- [`IIbanGenerator`](./Test-helpers)

## Service lifetime

The validator is designed to be used as a **singleton**, reducing initialization time. It loads country rules once and caches prepared rules by country code. This allows [higher throughput](../blob/main/test/IbanNet.Benchmark/BenchmarkResults.md), especially in web APIs.

> Avoid creating an instance of `IbanValidator` upon each individual validation. If you need further proof, look at the [benchmark results](https://github.com/skwasjer/IbanNet/blob/main/test/IbanNet.Benchmark/BenchmarkResults.md).

## Migrating from v6.x

The options and builder APIs (`IbanValidatorOptions`, `IIbanNetOptionsBuilder`, and the DI configure overloads) were removed in v7.0. Replace `UseRegistryProvider(...)` with `IIbanRegistryProvider` registrations and `WithRule(...)` with `IIbanValidationRule` registrations. Replace `UseRegistry(registry)` with a direct `IIbanRegistry` registration; do not combine it with provider registrations. For manual construction, pass the registry and rules to `IbanValidator(registry, rules)`.

[^current-registry]: When the configured registry is activated, it is assigned to `IbanRegistry.Current` by default. Pass `preserveCurrentRegistry: true` to `AddIbanNet()` or `RegisterIbanNet()` to leave the existing value unchanged. This static property is process-wide; prefer injected parsers/registries for per-request or multi-tenant use. Microsoft DI cannot manage a direct registry registered after `AddIbanNet()`.
