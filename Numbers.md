Numbers are numeric integer or real values that support arithmetic operations. They are floating-point values with an [extended precision](https://en.wikipedia.org/wiki/Extended_precision) whose value range is represented by the constants [MinValue](System.MinValue) and [MaxValue](System.MaxValue). Numbers support three ways of notation: _Decimal_, _scientific_ and _hexadecimal_, see below for a detailed overview and explaination.

## Decimals
Decimals use the standard numeric notation, common in most programming languages. They start with a digit from `0` to `9` and may contain a dot separating the integer from the fractional part. Decimals may also use the _scientific notation_ with a ten's exponent. The following code demonstrates how decimal numbers can be used:
```
121 \represents 121.0\
5.79 \represents 5.79\
28. \represents 28.0 as trailing zeros in fractional parts are optional\
8e2 \represents 800.0\
2.61e-4 \represents 0.000261\
```

## Hexadecimals
Hexadecimals are numbers to the base 16. Like most common languges, MFL supports their notation using a special indicator. They are prepended by a dollar sign (`$`), similar to Pascal. Hexadecimals in MFL follow the same syntax and limitations as those in Pascal, including **not** supporting fractional parts or the scientific notation. They contain a number of digits from `0` to `9` and from `a` to `f`. Char casing is ignored, but the convention recommends the use of lowercase numbers. Just like normal decimal numbers, hexadecimals are internally stored as floating-point numbers with no special treatment. To convert an integer number back to its hexadecimal [string](Strings) representation, use the [`Hex`](System.Hex) function from the `System` package.

## Types
There are different numeric [types](Types) available to be used as type constraints for function parameters or for different purposes:

Type                          | Supported values
---                           | ---
[`Number`](System.Number)     | All numbers (including [`Inf`](System.Inf) and [`NaN`](System.NaN))
[`Positive`](System.Positive) | All positive numbers (including `0`, `Inf` and `NaN`)
[`Negative`](System.Negative) | All negative numbers (including `0`, `-Inf` and `NaN`)
[`PosInt`](System.PosInt)     | Positive integer numbers (including `0`)
[`NegInt`](System.NegInt)     | Negative integer numbers (including `0`)
[`Int8`](System.Int8)         | Integer numbers between `-128` and `127`
[`Int16`](System.Int16)       | Integer numbers between `-32768` and `32767`
[`Int32`](System.Int32)       | Integer numbers between `-2147483648` and `2147483647`
[`Int64`](System.Int64)       | Integer numbers between `-9223372036854775808` and `9223372036854775807`
[`UInt8`](System.UInt8)       | Positive integer numbers between `0` and `255`
[`UInt16`](System.UInt16)     | Positive integer numbers between `0` and `65535`
[`UInt32`](System.UInt32)     | Positive integer numbers between `0` and `4294967295`
[`UInt64`](System.UInt64)     | Positive integer numbers between `0` and `18446744073709551615`

## Operators
### Type check
Like any other data type, numbers support the type compatibility check operator (`?:`). It returns [`True`](System.True) on [`Number`](System.Number), but also any other type that supports the respected value(s).

## Type constructors
Additionally, there are a number of [type constructors](<Type constructors>) available for more specific constraints. These type constructors support only numeric types: