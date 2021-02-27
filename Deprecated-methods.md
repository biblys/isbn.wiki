## `isValid` and `getErrors`

Before 2.1.0:
- the `isValid` method was the only way to check an ISBN’s validity. It returned a boolean. 
- the `getErrors` method was the only way to get an ISBN’s validity problems. It returned a list of errors as a string. 

```php
$isbn = new Isbn("9781234567890");
if ($isbn->isValid()) {
  echo "Yay! this ISBN is valid!";
} else {
  $errors = $isbn->getErrors();
  echo "Sorry, $this SBN is invalid because: $errors";
}
```

Starting from 2.4.0, `isValid` and `getErrors` nows both issue a deprecation warning:

> Isbn->isValid is deprecated and will be removed in the future. Use ISBN::validateAs… methods instead.

> Isbn->getErrors is deprecated and will be removed in the future. Use ISBN::validateAs… methods instead.

The recommend way to do validation is now to use one of the `ISBN::validateAs…` static methods introduced in 2.4.0. Each format that can be parsed by the library has its own validation method:

- `validateAsIsbn10`
- `validateAsIsbn13`
- `validateAsEan13`

They throw an `Exception` if the string passed as the first argument does not matched the required format. 

```php
try {
    $input = "978-2-84344-949-9";
    $isbn13 = ISBN::validateAsIsbn13($input);
    echo "ISBN $input is valid!";
} catch(Exception $e) { // Will throw because third hyphen is misplaced
    echo "ISBN $input is invalid: ".$e->getMessage();
}
```

Note that the `convertAs…` methods also will throws an `Exception` if input is so badly formed that in cannot be parsed, but otherwise it will still attempt to format the input event is hyphen are misplaced or checksum character is invalid.