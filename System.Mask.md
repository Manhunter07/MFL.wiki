## Declaration
```
function Mask(Output, Dummy &&) = \built-in\
```

## Description
The `Mask` [function](Functions) in the [`System`](System) package allows an evaluation of one or more expressions without an impact on the result. It _covers up_ their values and simply returns the `Output` [parameter](<Function parameters>) argument. None of the parameters have a type constraint or a default value. The second parameter accept a variable argument count (one or more) which will be ignored.

## Remarks
Please keep in mind that this function, although being formally _functional_, tries to weaken the concept of _functional determination_ in this language by allowing you to pass values that do not have an impact on the output. This is not strictly _non-functional_, but does not go well with the concept of _no value being wasted_.