To convert an `Iban` type to a string, call the `ToString(IbanNet.IbanFormats format)` method:

| Format | Format specifier | Example |
|--|--|--|
| `Electronic` (default) | `E` | NL91ABNA0417164300 |
| `Print` | `P` | NL91 ABNA 0417 1643 00 |
| `Obfuscated` | `O` | XXXXXXXXXXXXXXXX4300 |

## Example

```csharp
IIbanParser parser = new IbanParser(new IbanValidator());
Iban iban = parser.Parse("NL91 ABNA 0417 1643 00");
Debug.WriteLine(iban.ToString(IbanFormat.Obfuscated));  // XXXXXXXXXXXXXXXX4300

// Or with string interpolation:
Debug.WriteLine($"{iban:O}");  // XXXXXXXXXXXXXXXX4300

```

By convention, it is recommended to use the `Electronic` format when persisting an IBAN in a database, file or otherwise.