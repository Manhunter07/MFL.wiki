Booleans are binary values that support two distinct states: _true_ (represented by [`True`](System.True)) and _false_ (represented by [`False`](System.False)). A boolean can be either, but not both or none. The [`Boolean`](System.Boolean) type represents the common type constraint for boolean values.

## Operators
> **See also:** [_Operators#Booleans_](Operators#Booleans)

### Unary
Operator | Operation
---      | ---
`+`      | 
`-`      | Negation (_NOT_)

The positive prefix operator (`+`) does not perform any operation.

A [_negation_](https://en.wikipedia.org/wiki/Negation) (`-`), also known as _logical NOT_, inverts the operand and returns `True` for `False` and `False` for `True`.

### Binary
Operator | Operation
---      | ---
`+`      | [Conjunction (_AND_)](<#Conjunction>)
`*`      | [Disjunction (_OR_)](#Disjunction)
`?=`     | Equality

#### Conjunction
First operand | Second operand | Result
---           | ---            | ---
`False`       | `False`        | `False`
`False`       | `True`         | `False`
`True`        | `False`        | `False`
`True`        | `True`         | `True`

A [_conjunction_](<https://en.wikipedia.org/wiki/Logical conjunction>) (`+`), also known as _logical AND_, returns `True` if both operands are `True`, otherwise `False`.

#### Disjunction
First operand | Second operand | Result
---           | ---            | ---
`False`       | `False`        | `False`
`False`       | `True`         | `True`
`True`        | `False`        | `True`
`True`        | `True`         | `True`

A [_disjuncion_](<https://en.wikipedia.org/wiki/Logical disjunction>) (`*`), also known as _logical OR_, returns `True` if either operand is `True`, otherwise `False`.

#### Type check
Like any other data type, booleans support the type compatibility check operator (`?:`). It returns [`True`](System.True) on the [`Boolean`](System.Boolean) type, but also any other type that supports the respected value(s).

## See also
* [System.BooleanType](System.BooleanType)
* [Boolean evaluation](<Boolean evaluation>)