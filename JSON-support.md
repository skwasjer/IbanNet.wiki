The `Iban` type supports serialization to and from JSON. This allows the type to be used directly in your models/DTO/API contracts (versus using the `string` type), while retaining the ability to be represented in JSON correctly.

- When deserializing from `string` to `Iban`, validation occurs automatically.
- When serializing from `Iban` to `string`, the value is formatted using the [Electronic](Formatting-an-IBAN) format.

## System.Text.Json

IbanNet comes with built-in support for `System.Text.Json` to serialize/deserialize the `Iban` type to and from JSON.

> System.Text.Json conversion is supported by the .NET Standard 2.1 and .NET 10.0 IbanNet targets. The .NET Standard 2.0 and .NET Framework targets do not include this converter.

When deserializing, JSON `null` maps to `null`. Empty or whitespace-only strings are rejected with a `JsonException`, as are nonblank strings that are not valid IBANs. Exception messages describe the invalid value without including the supplied string.

### Example

```csharp
public record Payment(Iban BankAccountNumber, decimal Amount) { }

IIbanParser parser = ..; // Resolve from dependency injection, or construct with a registry.

Payment payment1 = new Payment(parser.Parse("NL91 ABNA 0417 1643 00"), 100M);
var options = new System.Text.Json.JsonSerializerOptions();
options.Converters.Add(new IbanJsonConverter(parser));
string json = System.Text.Json.JsonSerializer.Serialize(payment1, options);

// Produces: {"BankAccountNumber":"NL91ABNA0417164300","Amount":100}

Payment payment2 = System.Text.Json.JsonSerializer.Deserialize<Payment>(json, options);
bool isSame = payment2.Equals(payment1); // true
```

## Newtonsoft.Json / JSON.NET

JSON.NET has type converter support and as such - to avoid a dependency on the Newtonsoft library - IbanNet does **not** provide a dedicated `JsonConverter`. Instead, for conversion [the provided type converter](./Type-conversion) will be used, requiring no additional setup or configuration.

### Example

```csharp
public record Payment(Iban BankAccountNumber, decimal Amount) { }

IIbanParser parser = ..; // Used directly here; type-converter fallback behavior is described below.

Payment payment1 = new Payment(parser.Parse("NL91 ABNA 0417 1643 00"), 100M);
string json = JsonConvert.SerializeObject(payment1);

// Produces: {"BankAccountNumber":"NL91ABNA0417164300","Amount":100}

Payment payment2 = JsonConvert.DeserializeObject<Payment>(json);
bool isSame = payment2.Equals(payment1); // true
```


#### Registry selection

The parameterless `IbanJsonConverter` uses `IbanRegistry.Current`. To use a specific registry with System.Text.Json, configure an `IbanJsonConverter` with an `IIbanParser`, as shown above. The Newtonsoft.Json path uses the `IbanTypeConverter`; it uses an `IIbanParser` or `IIbanRegistry` from the conversion context when available, and otherwise falls back to `IbanRegistry.Current`. These conversion paths use built-in parsing rules, not application-specific validation rules.
