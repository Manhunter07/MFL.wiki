Booleans are binary values that support two distinct states: _true_ (representd by [`True`](System.True)) and _false_ ([`False`](System.False)). A boolean can be either, but not both or none. The [`Boolean`](System.Boolean) type represents the common type constraint for boolean values.

## Operators
> **See also:** [_Operators#Booleans_](Operators#Booleans)

### Unary
Operator | Operation
---      | ---
`+`      | 
`-`      | Not

_NOT_ inverts the operand and returns `True` for `False` and `False` for `True`.

### Binary
Operator | Operation
---      | ---
`+`      | [And](#And)
`*`      | [Or](#Or)

#### _And_
First operand | Second operand | Result
---           | ---            | ---
`False`       | `False`        | `False`
`False`       | `True`         | `False`
`True`        | `False`        | `False`
`True`        | `True`         | `True`

_AND_ (`+`) returns `True` if both operands are `True`, otherwise `False`.

#### _Or_
First operand | Second operand | Result
---           | ---            | ---
`False`       | `False`        | `False`
`False`       | `True`         | `True`
`True`        | `False`        | `True`
`True`        | `True`         | `True`

_OR_ (`*`) returns `True` if either operand is `True`, otherwise `False`.