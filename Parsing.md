Use the static `Iban.Parse` and `Iban.TryParse` methods for convenient parsing:

```csharp
Iban iban = Iban.Parse("NL91 ABNA 0417 1643 00");
```

Static parsing uses `IbanRegistry.Current`, which defaults to `IbanRegistry.Default`. Assigning a custom registry to `Current` changes parsing process-wide; use an explicitly configured parser when a registry should apply only to a particular part of the application.

```csharp
IbanRegistry.Current = customRegistry;
Iban iban = Iban.Parse("NL91 ABNA 0417 1643 00");
```

## Character-span parsing

On the `net10.0` target, `Iban` implements `ISpanParsable<Iban>`, which lets generic code parse directly from a character span:

```csharp
static T Parse<T>(ReadOnlySpan<char> value) where T : ISpanParsable<T>
    => T.Parse(value, provider: null);

Iban iban = Parse<Iban>("NL91 ABNA 0417 1643 00".AsSpan());
```

The format provider is ignored, and this static interface path uses `IbanRegistry.Current`. To parse a span with an explicitly selected registry, use `IIbanSpanParser`:

```csharp
IIbanSpanParser spanParser = new IbanParser(customRegistry);
Iban iban = spanParser.Parse("NL91 ABNA 0417 1643 00".AsSpan());
```

`IIbanSpanParser` is available on the .NET 10 and .NET Standard 2.1 assets and is also registered by both DI integrations on those assets.

To select a registry without changing the process-wide value, pass it to `IbanParser`:

```csharp
IIbanParser parser = new IbanParser(customRegistry);
Iban iban = parser.Parse("NL91 ABNA 0417 1643 00");
```

When parsing fails, `Parse` throws an `IbanFormatException`. Use the exception's `Result` property to check what type of error occurred:

```csharp
try
{
    Iban iban = parser.Parse("NL91 ABNA 0417 1643 00");
}
catch (IbanFormatException ex)
{
    if (ex.Result is InvalidCheckDigitsResult)
    {
        ...
    }
}
```

## TryParse

Use `TryParse` to parse without throwing an exception:

```csharp
if (Iban.TryParse("NL91 ABNA 0417 1643 00", out Iban? iban))
{
    // Use iban.
}

// Or use parser.TryParse(...) when selecting a registry explicitly.
```

Parsing checks the IBAN against the selected registry and built-in rules. It does not run application-specific `IIbanValidationRule` instances; use `IIbanValidator` when custom validation is required.

## Sanitation

- Spaces and tabs are removed, and ASCII lowercase letters are converted to uppercase before validation.
- Punctuation and line breaks are preserved during normalization and may cause parsing to fail.
