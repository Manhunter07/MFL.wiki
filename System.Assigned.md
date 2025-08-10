## Declaration
```
function Assigned(Value): System.Boolean = \built-in\
```

## Description
> **See also:** [Boolean evaluation](<Boolean evaluation>)

The `Assigned` [function](Functions) in the [`System`](System) package determines whether or not the passed value is empty. It returns [`True`](System.True) on non-empty and [`False`](System.False) on empty (_falsy_) values. Emptiness is defined as either [`Null`](System.Null), [`Nil`](System.Nil) (for [references](References)), [`False`](System.False) (for [booleans](Booleans)), `0` (for [numbers](Numbers)), `""` (for [strings](Strings)), `[]` (for [arrays](Arrays)) or `{}` (for [records](Records)).

## Remarks
* For numbers, some rounded values close to `0` may result in a `0` representation, but are not treated as actual _falsy_ values because their _zero flags_ are not set
* Strings with the value `"0"` or `"False"` do not count as _falsy_ and thus, do not cause this function to result `False`

## See also
* [System.Declared](System.Declared)