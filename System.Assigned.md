## Declaration
```
function Assigned(Value): System.Boolean = \built-in\
```

## Description
> **See also:** [Boolean evaluation](<Boolean evaluation>)

The `Assigned` [function](Functions) in the [`System`](System) package determines whether or not the passed value is empty. It returns [`True`](System.True) on non-empty and [`False`](System.False) on empty (_falsy_) values. Emptiness is defined as either [`Nil`](System.Nil) (for [references](References)), `0` (for [numbers](Numbers)), `""` (for [strings](Strings)), `[]` (for [arrays](Arrays)) or `{}` (for [records](Records)).

## See also
* [System.Declared](System.Declared)