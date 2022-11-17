References are pointer values that address either a [variable](Variables), [function](Functions) or [type](Types). Their value can be a reference to either a declared variable, a declared function, a declared type or an [anonymous function](<Statements#Anonymous functions>).

Unassignd references are represented by the special value of [`Nil`](System.Nil). Such cannot be de-referenced: de-referencing an unassigned reference causes an exception.

## Operators
> **See also:** [_Operators#References_](Operators#References)

### Unary
Operator | Operation
---      | ---
`?`      | Signus

The _signus_ of a reference is `0` for unassigned references or `1` otherwise.

### Binary
Operator | Operation
---      | ---
`?`      | Comparison

The _comparison_ of two references returns the comparison result of their _signuses_.
This is `0` for two identical operands, `-1` if only the first operand is unassigned or `1` if only the second operand is unassigned.

## See also
* [System.ReferenceType](System.RefereceType)