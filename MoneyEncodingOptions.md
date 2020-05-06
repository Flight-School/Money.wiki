# MoneyEncodingOptions

Custom encoding options for `Money` values.

``` swift
public struct MoneyEncodingOptions: OptionSet
```

Configure the encoding behavior either
by using the `JSONDecoder.moneyEncodingOptions` property
or by setting the `CodingUserInfoKey.moneyEncodingOptions` key
in the encoder's `userInfo` property.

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

### `omitCurrency`

Encodes the `Money` value as a single value,
without specifying a currency.

``` swift
let omitCurrency
```

### `encodeAmountAsString`

Encodes the string representation of `amount`
instead of the built-in `Decimal` encoding.

``` swift
let encodeAmountAsString
```
