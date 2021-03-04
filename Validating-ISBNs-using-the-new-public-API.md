## Strict validation using the `Isbn::validateAs…` methods

The [2.3.0](https://github.com/biblys/isbn/releases/tag/2.3.0) update introduced three new validation methods: 

- `Isbn::validateAsIsbn10 ( string $value ) : void`
- `Isbn::validateAsIsbn13 ( string $value ) : void`
- `Isbn::validatAsEan13 ( string $value ) : void`

These methods are the recommended way if you want to strictly assert that a string is a valid ISBN-10, ISBN-13 or EAN-13.

They throw exceptions if string passed as an argument: 
- is parsable (and thus, can be converted to a valid ISBN) but does not match the excepted format,
- or if it can even be parsed at all.

Example:

```php
$input = "9781234567890";

try {
  Isbn::validateAsIsbn13($input);
 	echo "ISBN $input is valid!";
} catch(Exception $e) {
  echo "ISBN $input is invalid!";
}
```