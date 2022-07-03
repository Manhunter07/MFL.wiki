Numbers are numeric integer or real values that support arithmetic operations.

## Types
There are different numeric [Types](Types) available to be used as type constraints for function parameters or for different purposes:

Type                          | Supported values
---                           | ---
[`Number`](System.Number)     | All numbers (including [`Inf`](System.Inf) and [`NaN`](System.NaN))
[`Positive`](System.Positive) | All positive numbers (including `0`, `Inf` and `NaN`)
[`Negative`](System.Negative) | All negative numbers (including `0`, `-Inf` and `NaN`)
[`Integer`](System.Integer)   | All integer numbers
[`PosInt`](System.PosInt)     | Positive integer numbers (including `0`)
[`NegInt`](System.NegInt)     | Negative integer numbers (including `0`)

## Type constructors
Additionally, there are a number of [type constructors](<Type constructors>) available for more specific constraints. These type constructors support only numeric types: