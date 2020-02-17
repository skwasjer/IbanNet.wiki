An IBAN can be parsed into an `Iban` type using the `IbanParser` class:

```csharp
IIbanParser parser = new IbanParser(new IbanValidator());
Iban iban = parser.Parse("NL91ABNA0417164300");
```

When parsing fails, an `IbanFormatException` is thrown. Use the `Error` property to check what type of error occurred.

Alternatively to parse an IBAN without throwing an exception, use `TryParse`.

```csharp
IIbanParser parser = new IbanParser(new IbanValidator());
bool success = parser.TryParse("NL91ABNA0417164300", out Iban iban);
```

> Note: an IBAN value does not need to be sanitized for whitespace, as the parser ignores whitespace.
