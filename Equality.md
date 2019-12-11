## Comparing `Iban` instances for equality

`Iban` instances can be compared with eachother using `==`, `!=` or `Equals`.

Whitespace is ignored when comparing two `Iban` values.

### Example

```csharp
Iban iban1 = Iban.Parse("NL91 ABNA 0417 1643 00");
Iban iban2 = Iban.Parse("NL91ABNA0417164300");
Iban iban3 = Iban.Parse("BE68 5390 0754 7034");
Debug.WriteLine(iban1 == iban2); // True
Debug.WriteLine(iban1 == iban3); // False