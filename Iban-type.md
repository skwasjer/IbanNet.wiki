The `Iban` type encapsulates an IBAN and is ideal for use in you domain/business logic layer. Because you now have a strong type (similar to using a value object), your code becomes more reliable and maintainable. It is trivial to hook up to object-to-object mappers, ORM's, serializers, etc.

The type implements several interoperability interfaces and provides helper methods and properties which makes integration with your API/infrastructure layers easy:
* [Parsing an IBAN](./Parsing)
* [`Country`, `Bban`, `BankIdentifier`, `BranchIdentifier` properties](./Properties)
* [Formatting an IBAN](./Formatting-an-IBAN)
* [Test for equality](./Equality)
* [Type conversion to and from string](./Type-conversion)
* [JSON conversion](./JSON-support)
* Object mapping examples
  * [AutoMapper](https://github.com/skwasjer/IbanNet/wiki/AutoMapper-example)
  * [Entity Framework](https://github.com/skwasjer/IbanNet/wiki/Entity-Framework)

Do check some working code examples in the repository [./examples](../tree/main/examples) folder for some use cases.