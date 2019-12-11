The `IbanNet.DataAnnotations` package provides support to validate IBAN user input with Microsoft DataAnnotations.

## Usage

### By property

```csharp
public class InputModel
{
    [Iban]
    public string BackAccountNumber { get; set; }
}

// MVC
public class MyMvcController : Controller
{
    [HttpPost]
    public ActionResult Save(InputModel model)
    {
        if (ModelState.IsValid)
        {
            // ..
        }
    }
}

// Web API
public class MyWebApiController : ApiController
{
    [HttpPost]
    public IHttpActionResult Save(InputModel model)
    {
        if (ModelState.IsValid)
        {
            // ..
        }
    }
}

```

### By parameter

```csharp
public class MyController : Controller
{
    [HttpPost]
    public ActionResult Save([Iban] string bankAccountNumber)
    {
        if (ModelState.IsValid)
        {
            // ..
        }
    }
}
```

## Dependency injection

The `System.ComponentModel.DataAnnotations.ValidationContext` provides an `IServiceProvider` for resolving dependencies. IbanNet uses this to resolve an `IIbanValidator`. If no instance of `IIbanValidator` is resolved from the DI container, the static `Iban.IbanValidator` property is used instead.

## FAQ

### How about directly using the Iban type?

Because the [`Iban`](../../README.md) type itself has `TypeConverter` support, it can also be directly used in an input model, negating the need for this library.

#### Example

```csharp
public class InputModel
{
   public Iban BackAccountNumber { get; set; }
}
```

> See [IbanTypeConverter](../IbanNet/TypeConverters/IbanTypeConverter.cs). The converter will be called during model binding allowing proper deserialization.

However in this situation - when a validation error occurs - instead of gracefully populating the `ModelStateDictionary`, an exception is thrown during model binding. Whether or not that is acceptable depends on the project/team.

## Additional info

For more detailed info please visit:

- [Basic Introduction to Data Annotation in .Net Framework](https://code.msdn.microsoft.com/Basic-Introduction-to-Data-244734a4)
- [System.ComponentModel.DataAnnotations Namespace](https://msdn.microsoft.com/en-US/library/System.ComponentModel.DataAnnotations.aspx)

