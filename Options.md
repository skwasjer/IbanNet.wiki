The default options are fine for most use cases. IbanNet however does have a limited set of options:

- Registry
- Strict vs loose validation
- Custom post-validation rules

## Registry

TODO

## Strict vs loose validation

IbanNet by default validates every IBAN using strict validation rules. You can choose to use loose validation mode, which is a little less strict (the structure of an IBAN is not validated, allowing false positives) but also around 20% faster.

To enable loose mode, configure the validator:

```csharp
var validator = new IbanValidator(new IbanValidatorOptions
{
    ValidationMethod = new LooseValidation()
});
```

There are some legitimate use cases where loose validation is acceptable, for instance within internal service domain boundaries, where the assumption can be safely made that an IBAN has already been strictly validated in prior workflows/processes.

## Custom post-validation rules

TODO