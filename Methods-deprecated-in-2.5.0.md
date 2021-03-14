Instantiating the Isbn class and using the following methods was deprecated in update 2.5.0. This usage will be supported until release 3.0 but using the new API (see README) is recommended.

- [`new Isbn`](#new-isbn)

## `new Isbn`

Instantiating the Isbn class now issues a deprecation warning:

> Instantiating the Isbn class is deprecated and will be removed in the future. Use Isbn::validateAs… methods instead.

See [README](https://github.com/biblys/isbn#usage) to learn how to parse, validate and convert ISBN using the new static public API.