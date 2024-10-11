To get a regex for an IBAN pattern, use the `ToRegexPattern()` extension:

## Example
```csharp
foreach (var country in IbanRegistry.Default)
{
    var regex = country.Iban.Pattern.ToRegexPattern();
    Console.WriteLine($"{country.TwoLetterISORegionName}: {regex}");
}
```
