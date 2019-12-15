The `Iban` type has `TypeConverter` support, allowing it the be converted to and from `string`. 

- Converting from string to `Iban` validation occurs automatically.
- Converting from `Iban` to string formats the value using the '[flat](Formatting-an-IBAN)' format.

## Converting to and from JSON

JSON.NET has type converter support:

```csharp
Iban bankAccountNumber1 = Iban.Parse("NL91ABNA0417164300");
var json = JsonConvert.SerializeObject(bankAccountNumber1); // \"NL91ABNA0417164300\"

Iban bankAccountNumber2 = JsonConvert.DeserializeObject<Iban>(json);
Debug.WriteLine(bankAccountNumber1 == bankAccountNumber2); // True
```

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
