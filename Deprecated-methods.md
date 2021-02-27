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

Starting from 2.4.0, `isValid` and `getErrors` nows both throw a deprecation warning:

> Isbn->isValid is deprecated and will be removed in the future. Use ISBN::validate... instead.
> Isbn->getErrors is deprecated and will be removed in the future. Use ISBN::validate... instead.

The recommend way to do this is now to use one of the `ISBN::validate*` static methods introduced in 2.1.0. Each format that can be parsed by the library has its own validation method:

- `validateAsIsbn10`
- `validateAsIsbn13`
- `validateAsEan13`

They throws an `Exception` if the string passed as the first argument does not matched the required format. 

```php
try {
    $input = "978-2-84344-949-9";
    $isbn13 = ISBN::validateAsIsbn13($input);
    echo "ISBN $isbn13 is valid!";
} catch(Exception $e) { // Will throw because third hyphen is misplaced
    echo "ISBN $input is invalid: ".$e->getMessage();
}
```

Note that the `format` method also throws an exception if formatting an invalid ISBN is attempted, so you don’t need to call `validate`  before `format`.

## getErrors

Before 2.1.0, 

```
$isbn = new Isbn("9781234567890");
if (!$isbn->isValid()) {
  $errors = $isbn->getErrors();
  echo "Sorry, ISBN is invalid because: $errors";
}
```

Starting from 2.4.0, it nows throws a deprecation warning:

> Isbn->getErrors is deprecated and will be removed in the future. Use Isbn->validate instead.

The recommend way to do this is now to use the `validate` method introduced in 2.1.0. It throws an exception if the ISBN is invalid. 

```
$isbn = new Isbn("9781234567890");
try {
  $isbn->validate();
} catch(Exception $e) {
  $error = $e->getMessage();
  echo "Sorry, ISBN is invalid because: $error";
}
```