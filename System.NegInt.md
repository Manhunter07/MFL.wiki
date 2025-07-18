## Declaration
```
type NegInt = rangeint(0, System.Inf)
```

## Description
The `NegInt ` type in the [`System`](System) package represents the a constraint for negative [numeric](Numbers) integer values, those being any integer numbers between (including) `0` and (excluding) [`-Inf`](System.Inf) (negative infinity), thus the additive inverses of all _natural_ numbers. Like all integer types, its values must not contain fractional digits and must not be special numbers like `-Inf` or [`NaN`](System.NaN). The value range for `NegInt` is a subset of that of the more generic [`Negative`](System.Negative) type. Except for zero `0`, [array](Arrays) indices are never supported by `NegInt`.

## See also
* [System.PosInt](System.PosInt)