## Declaration
```
const False = \built-in\
```

## Description
The `False` constant in the [`System`](System) package represents the False-value of a boolean expression. It is represented by `0` and invokes the `else`-branch when used in a conditional context (ie. in an [`if` statement](Statements#conditional-branching)). In MFL, `False` is declared as an integer of `0`. This does not mean however that _falsy_ values are limited to exactly this, but it is the one supported by the [`Boolean`](System.Boolean) type.

## See also
* [System.True](System.True)
* [System.LogicalNot](System.LogicalNot)
* [Boolean evaluation](<Boolean evaluation>)