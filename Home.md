IbanNet is a .NET library for validating and parsing [International Bank Account Numbers](https://en.wikipedia.org/wiki/International_Bank_Account_Number) (IBANs).

## Validate an IBAN

```csharp
IIbanValidator validator = new IbanValidator();
ValidationResult result = validator.Validate("NL91ABNA0417164300");
if (result.IsValid)
{
    // The IBAN is valid according to the configured registry and rules.
}
```

## Parse an `Iban`

```csharp
Iban iban = Iban.Parse("NL91 ABNA 0417 1643 00");
Console.WriteLine(iban.ToString(IbanFormat.Obfuscated));
```

Static parsing uses the process-wide `IbanRegistry.Current`, which defaults to `IbanRegistry.Default`. See [Parsing an IBAN](./Parsing) for explicit registry selection and the distinction between parsing and application-specific validation.