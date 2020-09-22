The `Iban` type has limited `TypeConverter` support, allowing it the be converted to and from `string`. 

- When converting from string to `Iban`, validation occurs automatically.
- When converting from `Iban` to string the value is formatted using the '[Electronic](Formatting-an-IBAN)' format.

## Converting to and from JSON

JSON.NET has type converter support:

```csharp
IIbanParser parser = new IbanParser(new IbanValidator());

Iban bankAccountNumber1 = parser.Parse("NL91 ABNA 0417 1643 00");
var json = JsonConvert.SerializeObject(bankAccountNumber1); // \"NL91ABNA0417164300\"

Iban bankAccountNumber2 = JsonConvert.DeserializeObject<Iban>(json);
Debug.WriteLine(bankAccountNumber1 == bankAccountNumber2); // True
```

> System.Text.Json does not have type converter support and requires that a [custom converter](https://docs.microsoft.com/en-us/dotnet/api/system.text.json.serialization.jsonconverter-1) is implemented. IbanNet does not provide one out of the box.

## AutoMapper

AutoMapper also has type converter support, so mapping in two directions is fairly straight forward to set up:

```csharp

public class SampleRequestModel
{
    public string BankAccountNumber { get; set; }
}

public class SampleDto
{
    public Iban BankAccountNumber { get; set; }
}

public class MappingProfile : Profile
{
    public MappingProfile()
    {
        CreateMap<SampleRequestModel, SampleDto>()
            .ForMember(
                dest => dest.BankAccountNumber,
                opts => opts.MapFrom(src => src.BankAccountNumber)
            )
            .ReverseMap();
    }
}
```

### Limited support

Unfortunately, most implementations that use type converters simply call [`ConvertFrom(Object)`](https://docs.microsoft.com/en-us/dotnet/api/system.componentmodel.typeconverter.convertfrom) (including those listed above) as opposed to [`ConvertFrom(ITypeDescriptorContext,CultureInfo,Object)`](https://docs.microsoft.com/en-us/dotnet/api/system.componentmodel.typeconverter.convertfrom). This means that an `IIbanValidator` cannot be resolved using the `IServiceProvider` provided by `ITypeDescriptorContext` since it will always return `null`. In such case, type conversion falls back to using the static `Iban.Validator` instance.

In previous versions of IbanNet, the static validator instance was used in several places by IbanNet. Since v4 its only use case is for type conversion, to be used as fallback validator when no validator instance can be resolved from an IoC container. It will have a default validator instance, but you can also set it to a custom configured validator instance.