The following methods were deprecated in update 2.3.0. They will be supported until release 3.0 but using the new API (see README) is recommended.

- [`Isbn->isValid`](#isbn-isvalid)
- [`Isbn->isValid` and `Isbn->getErrors`](#isbn-isvalid-and-isbn-geterrors)
- [`Isbn-validate`](#isbn-validate)
- [`Isbn-format`](#isbn-format)


## `Isbn->isValid`

TLDR: if you want to replicate the exact behavior `Isbn->isValid` in your implementation, you can replace it with `Isbn::isParsable` without instantiating the `Isbn` class.

```php
// Legacy usage
$isbn = new Isbn("9781234567890")
if ($isbn->isValid()) { 
  echo "ISBN is valid!"; 
}

// New usage
if (Isbn::isParsable("9781234567890")) { 
  echo "ISBN is valid!";
}
```

[Learn more about the `Isbn::isParsable` method.](https://github.com/biblys/isbn/wiki/Validating-ISBNs-using-the-new-public-API#parsability-assertion-using-the--isparsable-method)

But you probably don’t need to! 

While the legacy `Isbn->format` method required you to validate a string before attempting to convert it to target format, using one of the new `Isbn::convertAs…` methods you can directly call the method and catch exceptions.

[Learn more about how to upgrade from `Isbn->format` to `Isbn::convertAs…`.](https://github.com/biblys/isbn/wiki/Methods-deprecated-in-2.3.0#isbn-format)

If you need to strictly validate a string against one of the format supported by the library (ISBN-10, ISBN-13, EAN-13), take a look at [the new `ISBN::validateAs…` methods](https://github.com/biblys/isbn/wiki/Validating-ISBNs-using-the-new-public-API#strict-validation-using-the-isbnvalidateas-methods), but please not that this does not replicate the behavior of `isValid`.

## `Isbn->isValid` and `Isbn->getErrors`

Introduced in 2.0:
- the `Isbn->isValid` method was used to check an ISBN’s validity. It returned a boolean. 
- the `Isbn->getErrors` method was used to get an ISBN’s validity problems. It returned a list of errors as a string. 

```php
// Deprecated usage
$isbn = new Isbn("9781234567890");
if ($isbn->isValid()) {
  echo "Yay! this ISBN is valid!";
} else {
  $errors = $isbn->getErrors();
  echo "Sorry, $this SBN is invalid because: $errors";
}
```

Starting from 2.3.0, `Isbn->isValid` and `Isbn->getErrors` nows both issue a deprecation warning:

> Isbn->isValid is deprecated and will be removed in the future. Use Isbn::validateAs… methods instead.

> Isbn->getErrors is deprecated and will be removed in the future. Use Isbn::validateAs… methods instead.

The recommend way to do validation is now to use one of the `Isbn::validateAs…` methods introduced in 2.3.0. They do not require to instantiate an `Isbn` object and can be called statically. Each format that can be parsed by the library has its own validation method:

- `Isbn::validateAsIsbn10(string $input): void`
- `Isbn::validateAsIsbn13(string $input): void`
- `Isbn::validateAsEan13(string $input): void`

They throw an `Exception` if the string passed as the first argument does not matched the required format. They do not return `true` for a valid input, but if now `Exception` was throwned, you can assume that input in valid.

```php
// New usage
try {
    $input = "978-2-84344-949-9";
    Isbn::validateAsIsbn13($input);
    echo "ISBN $input is valid!";
} catch(Exception $e) { // Will throw because third hyphen is misplaced
    echo "ISBN $input is invalid: ".$e->getMessage();
}
```

Note that the `Isbn::convertAs…` methods also will throws an `Exception` if input is so badly formed that in cannot be parsed, but otherwise it will still attempt to format the input event is hyphen are misplaced or checksum character is incorrect.

## `Isbn->validate`

Introduced in 2.1.0, the `Isbn->validate` method was a more modern way to validate an input, using exception. Still, it would only throw if parsing the string was impossible, and input would still be validated if, let's say, checksum was incorrect or hyphens were misplaced. Also, it was impossible to specify against which format (ISBN-10, ISBN-13, EAN-13) the input should be validated.

```php
// Deprecated usage
try {
    $input = new Isbn("978-284344-949-9");
    $input->validate();
    echo "ISBN $input is valid!";
} catch(Exception $e) { // Will not throw while one hyphen is missing because numbers are correct
    echo "ISBN $input is invalid: ".$e->getMessage();
}
```

Starting from 2.3.0, `Isbn->validate` will now issue a deprecation warning:

> Isbn->validate is deprecated and will be removed in the future. Use Isbn::validateAs… methods instead.

The recommend way to do validation is now to use one of the `Isbn::validateAs…` methods introduced in 2.3.0. They do not require to instantiate an `Isbn` object and can be called statically. Each format that can be parsed by the library has its own validation method:

- `Isbn::validateAsIsbn10(string $input): void`
- `Isbn::validateAsIsbn13(string $input): void`
- `Isbn::validateAsEan13(string $input): void`

They throw an `Exception` if the string passed as the first argument does not matched the required format. They do not return `true` for a valid input, but if now `Exception` was throwned, you can assume that input in valid.

```php
// New usage
try {
    $input = "978-2-84344-949-9";
    Isbn::validateAsIsbn13($input);
    echo "ISBN $input is valid!";
} catch(Exception $e) { // Will throw because third hyphen is misplaced
    echo "ISBN $input is invalid: ".$e->getMessage();
}
```

Note that the `Isbn::convertAs…` methods also will throws an `Exception` if input is so badly formed that in cannot be parsed, but otherwise it will still attempt to format the input event is hyphen are misplaced or checksum character is incorrect.

## `Isbn->format`

Introduced in 2.0, the `Isbn->format` method was used to convert a string into some representation of an ISBN (ISBN-10, ISBN-13, EAN-13 or GTIN-14). It would take the target format as first argument and return a formatted string.

```php
// Deprecated usage
try {
    $input = new Isbn("9782843449499");
    $isbn13 = $input->format("ISBN-13");
    echo "ISBN-13: $isbn13"; // will output "ISBN-13: 978-2-84344-949-9"
} catch(Exception $e) {
    echo "An parsing error occurred while attempting to format ISBN";
}
```

Starting from 2.3.0, `Isbn->format` will now issue a deprecation warning:

> Isbn->format is deprecated and will be removed in the future. Use Isbn::convertTo… methods instead.

The recommend way to do validation is now to use one of the `Isbn::convertTo…` methods introduced in 2.3.0. They do not require to instantiate an `Isbn` object and can be called statically. Each format handled by the library has its own validation method:

- `Isbn::convertToIsbn10(string $input): void`
- `Isbn::convertToIsbn13(string $input): void`
- `Isbn::convertToEan13(string $input): void`
- `Isbn::convertToGtin14(string $input): void`

As `Isbn->format`, they return the formatted ISBN as a string.

```php
// New usage
try {
    $isbn13 = Isbn::convertToIsbn13("9782843449499");
    echo "ISBN-13 $isbn13"; // Will output "ISBN-13 : 978-2-84344-949-9"
} catch(Exception $e) {
    echo "An parsing error occurred while attempting to format ISBN";
}
```

Note that the `Isbn::convertAs…` methods also will throw an `Exception` if input is so badly formed that in cannot be parsed, but otherwise they will still attempt to format the input event is hyphen are misplaced or checksum character is incorrect.