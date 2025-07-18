## Declaration
```
type PosInt = rangeint(0, System.Inf)
```

## Description
The `PosInt ` type in the [`System`](System) package represents the a constraint for positive [numeric](Numbers) integer values, those being any integer numbers between (including) `0` and (excluding) [`Inf`](System.Inf) (positive infinity), thus all _natural_ numbers. Like all integer types, its values must not contain fractional digits and must not be special numbers like `Inf` or [`NaN`](System.NaN). The value range for `PosInt` is a subset of that of the more generic [`Positive`](System.Positive) type. All [array](Arrays) indices are supported by `NegInt` and thus, the type is often used when passing an index.

## See also
* [System.NegInt](System.NegInt)