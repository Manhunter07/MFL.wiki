## Declaration
```
function Find(Value: System.Struct, Member): any = \built-in\
```

## Description
The `Find` [function](Functions) in the [`System`](System) returns the key of a [structured](System.Struct) value [member](Members) passed as argument for `Value`. If there is a memnber with that value, the function returns its key. If not, it returns `-1` (for [strings](Strings) and [arrays](Arrays)) or `""` (for [records](Records)).

## Remarks
In order to work with strings, the argument passed to `Member` must be a [single-character](System.Char) string. Otherwise, the function always returns `-1`.

When the function searches for a member value, the following rules apply:
* Checks are performed using the equal [operator](Operators) (`?=`)
* If the structure is an empty string (`""`) or array (`[]`), `Find` always returns `-1`
* If the structure is an empty record (`{}`), `Find` always returns `""`

## See also
* [System.Has](System.Has)
* [System.Contains](System.Contains)