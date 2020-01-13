# Money

```swift
public struct Money<Currency: CurrencyType>: Equatable, Hashable
```

An amount of money in a given currency.


## Inheritence

`Equatable`, `Hashable`

## Initializers

### init(_:)

```swift
public init(_ amount: Decimal)
```

Creates an amount of money with a given decimal number.



### init(_:)

```swift
public init(_ description: String)
```


### init(integerLiteral:)

```swift
public init(integerLiteral value: Int)
```


### init(floatLiteral:)

```swift
public init(floatLiteral value: Double)
```

Creates a new value from the given floating-point literal.


> **Important**: Swift floating-point literals are currently initialized
using binary floating-point number type,
which cannot precisely express certain values.
As a workaround, monetary amounts initialized
from a floating-point literal are rounded
to the number of places of the minor currency unit.
To express a smaller fractional monetary amount,
initialize from a string literal or decimal value instead.

> **Bug**: See https://bugs.swift.org/browse/SR-920


### init(unicodeScalarLiteral:)

```swift
public init(unicodeScalarLiteral value: Unicode.Scalar)
```


### init(extendedGraphemeClusterLiteral:)

```swift
public init(extendedGraphemeClusterLiteral value: Character)
```


### init(stringLiteral:)

```swift
public init(stringLiteral value: String)
```


### init(from:)

```swift
public init(from decoder: Decoder) throws
```


## Properties

### amount

```swift
var amount: Decimal
```

The amount of money.



### currency

```swift
var currency: CurrencyType.Type
```

The currency type.



### rounded

```swift
var rounded: Money<Currency>
```

A monetary amount rounded to
the number of places of the minor currency unit.



### description

```swift
var description: String
```


## Methods

### <(lhs:rhs:)

```swift
public static func <(lhs: Money<Currency>, rhs: Money<Currency>) -> Bool
```


### +(lhs:rhs:)

```swift
public static func +(lhs: Money<Currency>, rhs: Money<Currency>) -> Money<Currency>
```

The sum of two monetary amounts.



### +=(lhs:rhs:)

```swift
public static func +=(lhs: inout Money<Currency>, rhs: Money<Currency>)
```

Adds one monetary amount to another.



### -(lhs:rhs:)

```swift
public static func -(lhs: Money<Currency>, rhs: Money<Currency>) -> Money<Currency>
```

The difference between two monetary amounts.



### -=(lhs:rhs:)

```swift
public static func -=(lhs: inout Money<Currency>, rhs: Money<Currency>)
```

Subtracts one monetary amount from another.



### *(lhs:rhs:)

```swift
public static func *(lhs: Money<Currency>, rhs: Decimal) -> Money<Currency>
```

The product of a monetary amount and a scalar value.



### *(lhs:rhs:)

```swift
public static func *(lhs: Money<Currency>, rhs: Double) -> Money<Currency>
```

The product of a monetary amount and a scalar value.


> **Important**: Multiplying a monetary amount by a floating-point number
results in an amount rounded to the number of places
of the minor currency unit.
To produce a smaller fractional monetary amount,
multiply by a `Decimal` value instead.


### *(lhs:rhs:)

```swift
public static func *(lhs: Money<Currency>, rhs: Int) -> Money<Currency>
```

The product of a monetary amount and a scalar value.



### *(lhs:rhs:)

```swift
public static func *(lhs: Decimal, rhs: Money<Currency>) -> Money<Currency>
```

The product of a monetary amount and a scalar value.



### *(lhs:rhs:)

```swift
public static func *(lhs: Double, rhs: Money<Currency>) -> Money<Currency>
```

The product of a monetary amount and a scalar value.


> **Important**: Multiplying a monetary amount by a floating-point number
results in an amount rounded to the number of places
of the minor currency unit.
To produce a smaller fractional monetary amount,
multiply by a `Decimal` value instead.


### *(lhs:rhs:)

```swift
public static func *(lhs: Int, rhs: Money<Currency>) -> Money<Currency>
```

The product of a monetary amount and a scalar value.



### *=(lhs:rhs:)

```swift
public static func *=(lhs: inout Money<Currency>, rhs: Decimal)
```

Multiplies a monetary amount by a scalar value.



### *=(lhs:rhs:)

```swift
public static func *=(lhs: inout Money<Currency>, rhs: Double)
```

Multiplies a monetary amount by a scalar value.


Multiplies a monetary amount by a scalar value.


> **Important**: Multiplying a monetary amount by a floating-point number
results in an amount rounded to the number of places
of the minor currency unit.
To produce a smaller fractional monetary amount,
multiply by a `Decimal` value instead.


### *=(lhs:rhs:)

```swift
public static func *=(lhs: inout Money<Currency>, rhs: Int)
```

Multiplies a monetary amount by a scalar value.



### -(value:)

```swift
public static prefix func -(value: Money<Currency>) -> Money<Currency>
```

Subtracts one monetary amount from another.



### encode(to:)

```swift
public func encode(to encoder: Encoder) throws
```

