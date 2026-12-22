# Microsoft.Extensions.DependencyInjection

Install [`IbanNet.DependencyInjection.ServiceProvider`](https://www.nuget.org/packages/IbanNet.DependencyInjection.ServiceProvider/).

Call `AddIbanNet()` to register `IIbanValidator`, `IIbanParser`, `IIbanRegistry`, and `IIbanGenerator` as singletons. On the `net10.0` and `netstandard2.1` assets, `IIbanSpanParser` is also registered as the same singleton as `IIbanParser`. See the [dependency-injection overview](./Dependency-injection) for shared behavior and the Autofac guide.

## Registry providers

Register providers as `IIbanRegistryProvider` services. They may be added before or after `AddIbanNet()`, but must be registered before the registry is first resolved:

```csharp
services.AddIbanNet();
services.AddSingleton<IIbanRegistryProvider, PreferredRegistryProvider>();
services.AddSingleton<IIbanRegistryProvider, AdditionalRegistryProvider>();
```

Providers are combined in registration order. If providers define the same country code, the first provider wins. `PreferredRegistryProvider` and `AdditionalRegistryProvider` are illustrative user-defined types.

The built-in providers are `SwiftRegistryProvider` and `WikipediaRegistryProvider`. Swift is used as the fallback only when no direct registry or provider is registered; registering any provider disables that fallback. Wikipedia is an optional add-on, but its data does not conform to the official specification.

## Validation rules

Register application-specific rules as `IIbanValidationRule` services before the validator is first resolved:

```csharp
services.AddIbanNet();
services.AddSingleton<IIbanValidationRule, MyCustomRule>();
```

Built-in validation rules run first, followed by custom rules in service-registration order. These rules affect validation through `IIbanValidator`; parsing through `IIbanParser` uses built-in parsing rules only.

## Direct registry

A directly registered `IIbanRegistry` is an alternative to provider registrations. Do not register both, or register multiple direct registries; conflicts that Microsoft DI can observe throw an `InvalidOperationException` when the registry is activated.

Register a direct registry before `AddIbanNet()` so the extension can wrap it:

```csharp
services.AddSingleton<IIbanRegistry, MyCustomRegistry>();
services.AddIbanNet();
```

A direct registry registered after `AddIbanNet()` becomes the last Microsoft DI registration and can override the active registry without conflict validation or current-registry synchronization.

> **Note:** When the configured registry is activated, it is assigned to `IbanRegistry.Current` by default. Pass `preserveCurrentRegistry: true` to `AddIbanNet()` to leave the existing value unchanged. `Current` is process-wide; prefer injected parsers or registries for per-request or multi-tenant use.

## Migrating from v6.x

The options and builder APIs (`IbanValidatorOptions`, `IIbanNetOptionsBuilder`, and the configure overload) were removed in v7.0. Replace `UseRegistryProvider(...)` with `IIbanRegistryProvider` registrations and `WithRule(...)` with `IIbanValidationRule` registrations. Replace `UseRegistry(registry)` with a direct `IIbanRegistry` registration; do not combine it with provider registrations.

```csharp
services.AddIbanNet();
services.AddSingleton<IIbanRegistryProvider, MyCustomRegistryProvider>();
services.AddSingleton<IIbanValidationRule, MyCustomRule>();
```
