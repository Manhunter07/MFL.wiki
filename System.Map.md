## Declaration
```
function Map(Values: System.Struct, Mapper: function): System.Struct = \built-in\
```

## Description
The `Map` [function](Functions) in the [`System`](System) package maps an existing [structure](System.Struct) ([array](Arrays) or [record](Records)) to a new structure.

The second parameter is a function with one parameter. When the function is called, `System.Length(Values)` iterations are done through the structure and each element/field is passed as argument to `Mapper`. The mapper function shall return a value that replaces the individual element or field for the function result.

## Remarks
* The result's data type depends on the input and is identical to that of the argument passed as `Values` parameter.
* If the length of `Values` is zero, `Mapper` is never called and an empty array (`[]`) or record (`{}`) is returned.
* If `Creeper` demands more or less arguments than `1`, an exception is raised.

## See also
* [System.Creep](System.Creep)
* [System.Reduce](System.Reduce)
* [System.Filter](System.Filter)
* [System.Flatten](System.Flatten)