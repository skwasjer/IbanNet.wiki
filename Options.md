The default options are fine for most use cases. IbanNet however does have a limited set of options:

- Registry
- Strict vs loose validation
- Custom post-validation rules

## Registry

IbanNet is using the [Swift registry](https://www.swift.com/standards/data-standards/iban) in strict validation mode to ensure validation is according to the ISO 13616 standard. Swift is the official registration authority for national IBAN formats.

You can choose to implement a different provider by implementing `IIbanRegistryProvider` and `IStructureValidationFactory` and provide `IbanCountry` definitions based on different patterns.

Configure the new provider through the options:

```csharp
var validator = new IbanValidator(new IbanValidatorOptions
{
    Registry = new IbanRegistry
    {
        Providers =
        {
            new MyCustomProvider()
        }
    }
});
```

> More providers may be added in the future to IbanNet, f.ex. for unofficial, or pending IBAN formats. But this is still TBD.

## Strict vs loose validation

IbanNet by default validates every IBAN using strict validation rules. You can choose to use loose validation mode, which then ignores the structure of an IBAN but does validate for check digits, length, etc. Potentially this could lead to false positives but on the flip side is around 20% faster.

To enable loose mode, configure the validator:

```csharp
var validator = new IbanValidator(new IbanValidatorOptions
{
    ValidationMethod = new LooseValidation()
});
```

There are some legitimate use cases where loose validation is acceptable, for instance within internal service domain boundaries, where the assumption can be safely made that an IBAN has already been strictly validated in prior workflows/processes (for example through user input).

## Custom post-validation rules

TODO