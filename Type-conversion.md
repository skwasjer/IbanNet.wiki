The `Iban` type comes with `TypeConverter` support, allowing it the be converted to and from `string`. 

- When converting from string to `Iban`, validation occurs automatically.
- When converting from `Iban` to string the value is formatted using the '[Electronic](Formatting-an-IBAN)' format.

## IbanTypeConverter

There may be cases where you do not have direct access to the parser, or you are building generic converters/serializers where you do not know the type (to convert) at compile time, or you are using other libraries/API's that are not extensible but they do support type conversion.

An example is the JSON support for the `Iban` type via [JSON.NET/Newtonsoft](./JSON-support), which is entirely relying on type conversion without IbanNet having to take a dependency on the Newtonsoft library.

### Examples

#### From `string` type To `Iban` type:

```csharp
Type type = typeof(Iban);
string strValue = "NL91 ABNA 0417 1643 00";

TypeConverter typeConverter = TypeDescriptor.GetConverter(type); // returns instance of IbanTypeConverter
object value = typeConverter.ConvertFromInvariantString(strValue); // returns Iban: NL91ABNA0417164300
```

#### From `Iban` type to `string`:

```csharp
object value = ...; // a value of type Iban;

TypeConverter typeConverter = TypeDescriptor.GetConverter(value.GetType()); // returns instance of IbanTypeConverter
string strIban = typeConverter.ConvertToInvariantString(value);
```

Note: this produces effectively the same result as calling `value.ToString()` itself. It depends entirely on your use case.

#### Registry selection

When a conversion context provides services, `IbanTypeConverter` first looks for an `IIbanParser`, then an `IIbanRegistry`. If neither is available (as is common when a library calls `ConvertFrom(Object)` without a context), it uses `IbanRegistry.Current`.

The DI integrations assign their configured registry to `IbanRegistry.Current` when that registry is activated, unless `preserveCurrentRegistry: true` is specified. `Current` is process-wide; use an explicitly injected `IIbanParser` when a conversion needs a specific registry without changing global state. Parsing through the type converter uses built-in parsing rules and does not apply custom `IIbanValidationRule` instances.