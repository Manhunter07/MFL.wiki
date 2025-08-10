## Declaration
```
const NaN = \built-in\
```

## Description
The `NaN` [constant](Constants) in the [`System`](System) package represents the _NaN_ (_not-a-number_) value of a numeric expression. It is the arithmetic operation performed on a [number](Numbers).

## Remarks
* `NaN` does not count as a _falsy_ value for numbers
* Invoking some operators like `?` or comparisons on `NaN` may cause an undefined behaviour
* Invoking some operators like `+` or `-` on `NaN` will result in `NaN`
* Invoking some operators with `NaN` as both operators may cause an undefined behaviour

## See also
* [System.Inf](System.Inf)