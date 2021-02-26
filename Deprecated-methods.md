## isValid

Before 2.1.0, the  `isValid`  method was the only way to check an ISBN’s validity. It returned a Boolean. 

```
$isbn = new Isbn("9781234567890");
if ($isbn->isValid()) {
  echo "Yay! ISBN is valid!";
} else {
  echo "Sorry, ISBN is invalid";
}
```

Starting from 2.4.0, `isValid` nows throws a deprecation warning:

> Isbn->isValid is deprecated and will be removed in the future. Use Isbn->validate instead.

The recommend way to do this is now to use the  `validate`  method introduced in 2.1.0. It throws an exception if the ISBN is invalid. 

```
$isbn = new Isbn("9781234567890");
try {
  $isbn->validate();
  echo "Yay! ISBN is valid!";
} catch(Exception $e) {
  echo "Sorry, ISBN is invalid";
}
```

Note that the `format` method also throws an exception if formatting an invalid ISBN is attempted, so you don’t need to call `validate`  before `format`.

## getErrors

Before 2.1.0, the `getErrors` method was the only way to get an ISBN’s validity problems. It returned a list of errors as a string. 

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