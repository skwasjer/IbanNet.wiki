An IBAN can be parsed into an `Iban` type use an `IbanParser`:

```csharp
IbanParser parser = new IbanParser(new IbanValidator()); // Preferably resolve from IoC container
Iban iban = parser.Parse("NL91ABNA0417164300");
```

When parsing fails, an `IbanFormatException` is thrown, which contains an `Error` property which indicates the type of error that occurred.

To parse an IBAN without throwing an exception use `TryParse`.

```csharp
IbanParser parser = new IbanParser(new IbanValidator());
bool success = parser.TryParse("NL91ABNA0417164300", out Iban iban);
```