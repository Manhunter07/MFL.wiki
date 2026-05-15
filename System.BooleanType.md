## Declaration
```
const BooleanType = 2
```

## Description
The `BooleanType` [constant](Constants) in the [`System`](System) package represents the type code for [boolean values](Booleans), represented by the [`True`](System.True) and [`False`](System.False) constants. It is returned when retrieving the type of either constant using the [`TypeOf`](System.TypeOf) function and can be passed as arguments for [`TypeKind`](System.TypeKind)-typed parameters.

## Remarks
Other than the name might suggest, it is not a type but a constant. If you want to restrict function parameters to accept `True` or `False` only, use [`System.Boolean`](System.Boolean) instead.

## See also
* [System.NullType](System.NullType)
* [System.ReferenceType](System.ReferenceType)
* [System.NumberType](System.NumberType)
* [System.StringType](System.StringType)
* [System.ArrayType](System.ArrayType)
* [System.RecordType](System.RecordType)