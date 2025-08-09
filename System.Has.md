## Declaration
```
function Has(Value: System.Struct, Member): System.Boolean = \built-in\
```

## Description
The `Has` [function](Functions) in the [`System`](System) package checks if a [structured](System.Struct) value passed as argument for `Value` contains a [member](Members) by key. If there is a memnber with that key, the function returns [`True`](System.True). If not, it returns [`False`](System.False).

* If the structure is empty (`""`, `[]` or `{}`), `Has` always returns `False`
* If the data type of `Key` is not supported as key type for `Value`, `Has` returns `False` and no exception is raised

## See also
* [System.Contains](System.Contains)
* [System.Find](System.Find)