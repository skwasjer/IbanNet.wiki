An IBAN can be parsed into an `Iban` type use the static `Iban.Parse` and `Iban.TryParse` methods:

```csharp
Iban iban = Iban.Parse("NL91ABNA0417164300");
```

When parsing fails, an `IbanFormatException` is thrown, which contains an `Error` property which indicates the type of error that occurred.

## Parsing without throwing

To parse an IBAN without throwing an exception use `Iban.TryParse`.

```csharp
Iban iban;
bool success = Iban.TryParse("NL91 ABNA 0417 1643 00", out iban);
```

> When using `TryParse` fails, it is not possible to retrieve specific details as to why validation failed. If this is required, use the [`IIbanValidator`](Validating-an-IBAN).
