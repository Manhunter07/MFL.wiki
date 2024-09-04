_Numeric types_ are [types](Types) that support only [numbers](Numbers). They are used on function parameters for example, when a certain argument must be a special kind of number.

## Pre-declared types
The following types support all or a subset of numbers and are declared in the [`System`](System) package.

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