The `IbanNet.FluentValidation` package provides [FluentValidation](https://fluentvalidation.net/) support to validate IBAN user input.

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
        RuleFor(x => x.BankAccountNumber).Iban(ibanValidator);
    }
}
```

## Register the validator

### .NET Core example

- Register [IbanNet](Dependency-injection)
- Register validator
- Register FluentValidation

```csharp
services.AddIbanNet();
services.AddTransient<IValidator<InputModel>, InputModelValidator>()
services.AddFluentValidation();
```