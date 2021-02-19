Use the `IbanValidator` for full control over the validation. 

The benefit of using the validator is that it implements the `IIbanValidator` interface and can thus be easily mocked. Additionally, the `ValidationResult` provides extra context, like the matched country (if any).

### Example

```csharp
IIbanValidator validator = new IbanValidator();
ValidationResult validationResult = validator.Validate("NL91ABNA041716430");
if (validationResult.IsValid)
{
    // For example:
    if (validationResult.Country.TwoLetterISORegionName != "NL")
    {
        throw new InvalidOperationException("Please provide a Dutch bank account.");
    }
}
else
{
    Console.WriteLine(validationResult.Error.ErrorMessage);
}
```

## Error results

When an IBAN is invalid, the error is reported in the `ValidationResult.Error` property. Below a list of possible built-in errors:

| Type | Description |
| ---  | --- |
| `ErrorResult` | The base type of all errors. Custom rules should derive from this type to provide their own specific error. |
| `IllegalCharactersResult` | Contains non alphanumeric characters. |
| `IllegalCountryCodeCharactersResult` | Contains invalid country code characters. |
| `InvalidCheckDigitsResult` | Check digits are invalid. |
| `InvalidLengthResult` | Length is invalid. |
| `InvalidStructureResult` | Does not match expected pattern. |
| `UnknownCountryCodeResult` | The country code is unknown (not registered with IbanNet). |

### Example

```csharp
ValidationResult validationResult = validator.Validate(..);
if (validationResult.Error is InvalidLengthResult)
{
    .. 
}
```
