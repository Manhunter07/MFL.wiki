## Declaration
```
function Contains(Value: System.Struct, Member): System.Boolean = \built-in\
```

## Description
The `Contains` [function](Functions) in the [`System`](System) package checks if a [structured](System.Struct) value passed as argument for `Value` contains a [member](Members) by value. If there is a member with that value, the function returns [`True`](System.True). If not, it returns [`False`](System.False).

## Remarks
The second argument when calling `Contains` should be:
* A value supported by [`Char`](System.Char) for [strings](Strings)
* Any value for [arrays](Arrays) and [records](Records)

When the function checks for a member value, the following rules apply:
* If the structure is empty (`""`, `[]` or `{}`), `Contains` always returns `False`
* If the data type of `Member` is not supported as member type for `Value`, `Contains` returns `False` and no exception is raised

## See also
* [System.Has](System.Has)
* [System.Find](System.Find)