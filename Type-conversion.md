The `Iban` type has `TypeConverter` support, allowing it the be converted to and from `string`. 

For example, converting to and from JSON is supported automatically:

```csharp
Iban bankAccountNumber1 = Iban.Parse("NL91ABNA0417164300");
var json = JsonConvert.SerializeObject(bankAccountNumber1); // \"NL91ABNA0417164300\"
Iban bankAccountNumber2 = JsonConvert.DeserializeObject<Iban>(json);
Debug.WriteLine(bankAccountNumber1 == bankAccountNumber2); // True
```

Other examples are object mappers, like AutoMapper, ORM's, etc.
