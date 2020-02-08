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

- `ErrorResult` (base type)
- `ExceptionResult`
- `IllegalCharactersResult`
- `IllegalCountryCodeCharactersResult`
- `InvalidCheckDigitsResult`
- `InvalidLengthResult`
- `InvalidStructureResult`
- `UnknownCountryCodeResult`

> Custom rules may return other result types.

### Example

```csharp
ValidationResult validationResult = validator.Validate(..);
if (validationResult.Error is InvalidLengthResult)
{
    .. 
}
```
