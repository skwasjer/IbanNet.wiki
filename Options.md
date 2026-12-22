# Registry providers and validation rules

Configure the registry and custom validation rules directly. `IbanValidatorOptions` and the related builder/configure APIs from v6.x were removed in v7.0; see [Migrating from v6.x](#migrating-from-v6x) for migration guidance.

## Registry

IbanNet is by default using rules as defined by the [SWIFT registry](https://www.swift.com/standards/data-standards/iban) to validate strictly according to the [ISO 13616](https://www.iso13616.org/) standard. SWIFT is the official registration authority for national IBAN formats.

> Disclaimer: IbanNet is not endorsed or sponsored by SWIFT, or in any way affiliated. This library merely uses the specification as provided publicly by SWIFT.

The default registry containing the SWIFT specification is available as `IbanRegistry.Default`. It represents a dictionary of specifications keyed by country code.

### Other registry providers

IbanNet also supplies a registry provider based on data from [Wikipedia](https://en.wikipedia.org/wiki/International_Bank_Account_Number). The patterns defined on Wikipedia however are less exact in comparison to SWIFT, and some information is missing. This library only offers this provider as an alternative or supplement, and should only be used in cases where you really need have support for countries that are listed on Wikipedia, but not officially acknowledged by SWIFT.

When constructing a registry yourself, supply the providers in the order they should be consulted:

```csharp
IIbanRegistryProvider[] providers =
{
    new SwiftRegistryProvider(),
    new MyCustomRegistryProvider()
};

IIbanRegistry registry = new IbanRegistry(providers);
```

If multiple providers define the same country code, the first provider wins. An explicitly constructed registry uses only the providers supplied to it; add `SwiftRegistryProvider` if you want SWIFT data included. `IbanRegistry.Default` remains unchanged.

### Roll your own `IIbanRegistryProvider`

If you wish to extend or override validation patterns defined by the built-in providers, implement `IIbanRegistryProvider`. For examples of such an implementation, you can look at the source code of the built-in providers.

## Custom validation rules

To apply application-specific validation, implement `IIbanValidationRule` and return a custom error result when a value fails your rule. Built-in rules run first; custom rules run afterward and in the order supplied.

Use cases could be to verify banks, branch codes, etc.:

```csharp
class MyCustomError : ErrorResult
{
    public MyCustomError()
        : base($"Something was wrong.")
    {
    }
}

class MyCustomRule : IIbanValidationRule
{
    public ValidationRuleResult Validate(ValidationRuleContext context)
    {
        if (context.Value == "xxx")
        {
            // Return custom error if not valid.
            return new MyCustomError();
        }

        // Success.
        return ValidationRuleResult.Success;
    }
}
```

Pass the custom rules to the validator:

```csharp
IIbanValidator validator = new IbanValidator(registry, new[] { new MyCustomRule() });
```

`IbanParser` accepts a registry, not custom validation rules. Parsing uses built-in IBAN rules; use `IIbanValidator` for application-specific rules.

IbanNet also has a few built-in additional rules that are not active by default, but you can register in the same way:
- `AcceptCountryRule` accepts IBANs from specific countries and rejects all others.
- `RejectCountryRule` rejects IBANs from specific countries and accepts all others.
- `QrIbanRule` verifies that IBANs are valid (Swiss) QR IBANs.

## Migrating from v6.x

`IbanValidatorOptions` and the options-based `IbanValidator` constructor were removed in v7.0. Instead of storing the registry and custom rules in an options object, pass them directly to the validator:

```csharp
IIbanValidator validator = new IbanValidator(registry, new[] { new MyCustomRule() });
```

For dependency injection, replace `UseRegistryProvider(...)` with `IIbanRegistryProvider` registrations and `WithRule(...)` with `IIbanValidationRule` registrations. Replace `UseRegistry(registry)` with a direct `IIbanRegistry` registration; do not combine it with provider registrations. See the [Microsoft DI](./Dependency-injection-Microsoft) or [Autofac](./Dependency-injection-Autofac) migration guidance.