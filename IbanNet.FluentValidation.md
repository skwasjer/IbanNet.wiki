The `[IbanNet.FluentValidation](https://www.nuget.org/packages/IbanNet.FluentValidation/)` package provides [FluentValidation](https://fluentvalidation.net/) support to validate IBAN user input.

## Example model

Assuming we have a `string` property for the IBAN.

```csharp
public class InputModel
{
    public string BackAccountNumber { get; set; }
}
```

## Create a new validator

```csharp
using FluentValidation;
using IbanNet;
using IbanNet.FluentValidation;

public class InputModelValidator : AbstractValidator<InputModel>
{
    public InputModelValidator(IIbanValidator ibanValidator)
    {
        RuleFor(x => x.BankAccountNumber).NotNull().Iban(ibanValidator);
    }
}
```

## Register the validator

Make sure to register:

- [IbanNet](Dependency-injection)
- the validator
- FluentValidation

### .NET Core example

```csharp
services.AddIbanNet();
services.AddTransient<IValidator<InputModel>, InputModelValidator>()
services.AddFluentValidation();
```

## Not required

The `.Iban()` validator extension method does not require a property to be set, and as such a `null` value will be validated successfully. An empty string property however IS considered invalid. To disallow `null` values chain with the built-in FluentValidation `.NotNull()` extension.
