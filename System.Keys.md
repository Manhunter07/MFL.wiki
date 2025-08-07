## Declaration
```
function Keys(Value: System.Struct): array = \built-in\
```

## Description
The `Keys` [function](Functions) in the [`System`](System) package returns all [member](Members) keys within the structure passed as argument for the `Value` [parameter](<Function parameters>) in an array.
* If the argument holds a [string](Strings) or an [array](Arrays), the function returns all possible indices (this being a list of numbers from `0` to `Length(Value) - 1`)
* If the argument holds a [record](Records), the function returns all its key strings
* If the argument holds an empty structure (`""`, `[]` or `{}`), the function returns an empty array (`[]`)

## See also
* [System.Values](System.Values)
* [System.Length](System.Length)