# CurrencyType

A monetary unit.

``` swift
public protocol CurrencyType
```

## Requirements

### code

The three letter ISO 4217 currency code.

``` swift
var code: String
```

### name

The name of the currency.

``` swift
var name: String
```

### minorUnit

The number of decimal places used to express
any minor units for the currency.

``` swift
var minorUnit: Int
```

For example, the US Dollar (USD)
has a minor unit (cents)
equal to 1/100 of a dollar,
and therefore takes 2 decimal places.
The Japanese Yen (JPY)
doesn't have a minor unit,
and therefore takes 0 decimal places.
