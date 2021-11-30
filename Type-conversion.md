The `Iban` type has limited `TypeConverter` support, allowing it the be converted to and from `string`. 

- When converting from string to `Iban`, validation occurs automatically.
- When converting from `Iban` to string the value is formatted using the '[Electronic](Formatting-an-IBAN)' format.

## IbanTypeConverter

There may be cases where you do not have direct access to the parser, for example via other libraries/API's that are not extensible (or perhaps it is undesirable), but type converter support is available as an alternative (a good example is [JSON.NET/Newtonsoft](./JSON-support) and [AutoMapper](./Type-conversion#automapper)). In such case, the type converter decorated to the `Iban` type will be able to convert the Iban type to and from a string value, while also ensuring the IBAN's validity.

Technically, under the hood something like this would happen:

```csharp
TypeConverter typeConverter = TypeDescriptor.GetConverter(typeof(Iban)); // returns instance of IbanTypeConverter
Iban iban = (Iban)typeConverter.ConvertFromInvariantString("NL91 ABNA 0417 1643 00"); // Iban: NL91ABNA0417164300
```

## AutoMapper

AutoMapper has type converter support, so mapping in two directions is fairly straight forward to set up:

```csharp

public class PaymentRequest
{
    public string BankAccountNumber { get; set; }
}

public class Payment
{
    public Iban BankAccountNumber { get; set; }
}

public class MappingProfile : Profile
{
    public MappingProfile()
    {
        CreateMap<PaymentRequest, Payment>()
            // AutoMapper will use the type converter, so mapping is simple:
            .ForMember(
                dest => dest.BankAccountNumber,
                opts => opts.MapFrom(src => src.BankAccountNumber)
            )
            // And it works both ways
            .ReverseMap();
    }
}
```

### Limited support

Unfortunately, most implementations that use type converters simply call [`ConvertFrom(Object)`](https://docs.microsoft.com/en-us/dotnet/api/system.componentmodel.typeconverter.convertfrom) (including those listed above) as opposed to [`ConvertFrom(ITypeDescriptorContext,CultureInfo,Object)`](https://docs.microsoft.com/en-us/dotnet/api/system.componentmodel.typeconverter.convertfrom). This means that an `IIbanValidator` cannot be resolved using the `IServiceProvider` provided by `ITypeDescriptorContext` since it will always return `null`. In such case, type conversion falls back to using the static `Iban.Validator` instance.

The good news is that the default behavior of IbanNet's IoC integration packages also set the static `Iban.Validator` instance and thus everything should still work (apart from exceptional use cases).

> In previous versions of IbanNet, the static validator instance was used in several places by IbanNet. Since v4 its only use case is for type conversion, to be used as fallback validator when no validator instance can be resolved from an IoC container. It will have a default validator instance, but you can also set it to a custom configured validator instance.