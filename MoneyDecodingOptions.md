# MoneyDecodingOptions

Custom decoding options for `Money` values.

``` swift
public struct MoneyDecodingOptions: OptionSet
```

Configure the decoding behavior either
by using the `JSONDecoder.moneyDecodingOptions` property
or by setting the `CodingUserInfoKey.moneyDecodingOptions` key
in the decoder's `userInfo` property.

## Inheritance

`OptionSet`

## Initializers

### `init(rawValue:)`

``` swift
public init(rawValue: Int)
```

## Properties

### `rawValue`

``` swift
let rawValue: Int
```

### `requireExplicitCurrency`

Throws a `DecodingError` when attempting to decode
a `Money` value from a string or number value.

``` swift
let requireExplicitCurrency
```

By default, `Money` values are decoded from single values
using the associated `Currency` type.

### `requireStringAmount`

Throws an error when attempting to decode
`amount` from a floating-point number.

``` swift
let requireStringAmount
```

> Important: Foundation decoders currently decode number values using a binary floating-point number type, which cannot precisely express certain values. Specify this option to require monetary amounts to be decoded precisely from string representations.

> Bug: See https://bugs.swift.org/browse/SR-7054.

### `roundFloatingPointAmount`

Rounds `amount` to the number of places of the minor currency unit
when decoding from a floating-point number.

``` swift
let roundFloatingPointAmount
```
