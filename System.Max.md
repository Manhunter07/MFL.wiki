## Declaration
```
function Max(Value &&): any = \built-in\
```

## Description
The `Max` [function](Functions) in the [`System`](System) returns the highest of the values passed as arguments. All values passed as arguments to `Value` must be comparable to each other and must be of a value type that supports _greater-than_ comparisons.

## Remarks
* The function uses the _greater-than_ [operator](Operators) (`?>`) for comparison
* If the function encounters incomparable value types for arguments, an exception is raised
* If the function encounters values that do not support _greater-than_ comparisons, an exception is raised
* This function accepts any amount of arguments

## See also
* [System.Min](System.Min)
* [System.Sort](System.Sort)