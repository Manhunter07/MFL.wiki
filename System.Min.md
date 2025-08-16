## Declaration
```
function Min(Value &&): any = \built-in\
```

## Description
The `Min` [function](Functions) in the [`System`](System) returns the lowest of the values passed as arguments. All values passed as arguments to `Value` must be comparable to each other and must be of a value type that supports _less-than_ comparisons.

## Remarks
* The function uses the _less-than_ [operator](Operators) (`?<`) for comparison
* If the function encounters incomparable value types for arguments, an exception is raised
* If the function encounters values that do not support _less-than_ comparisons, an exception is raised
* This function accepts any amount of arguments

## See also
* [System.Max](System.Max)
* [System.Sort](System.Sort)