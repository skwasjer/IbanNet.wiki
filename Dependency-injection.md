IbanNet provides integrations for Microsoft.Extensions.DependencyInjection and Autofac. Both register the validator, parser, registry, and generator as singletons. On the `net10.0` and `netstandard2.1` package assets, they also register `IIbanSpanParser` as the same singleton as `IIbanParser`.

| Container | NuGet package | Registration |
| --- | --- | --- |
| Microsoft.Extensions.DependencyInjection | [`IbanNet.DependencyInjection.ServiceProvider`](https://www.nuget.org/packages/IbanNet.DependencyInjection.ServiceProvider/) | `services.AddIbanNet()` |
| Autofac | [`IbanNet.DependencyInjection.Autofac`](https://www.nuget.org/packages/IbanNet.DependencyInjection.Autofac/) | `container.RegisterIbanNet()` |

See the package-specific guides for setup and registration details:

- [Microsoft.Extensions.DependencyInjection](./Dependency-injection-Microsoft)
- [Autofac](./Dependency-injection-Autofac)

Both integrations compose registered registry providers in registration order, with the first provider winning when country codes overlap. Built-in validation rules run before container-registered rules, which retain their registration order. A directly registered `IIbanRegistry` is an alternative to provider registrations and cannot be combined with them.

For registry and validation concepts outside dependency injection, see [Registry providers and validation rules](./Options). For manual construction, pass the registry and rules to `IbanValidator(registry, rules)`.

The validator is designed to be used as a **singleton**, reducing initialization time. It loads country rules once and caches prepared rules by country code. See the [benchmark results](https://github.com/skwasjer/IbanNet/blob/main/test/IbanNet.Benchmark/BenchmarkResults.md) for details.
