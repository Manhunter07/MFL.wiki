## Declaration
```
const NumberType = 3
```

## Description
The `NumberType` [constant](Constants) in the [`System`](System) package represents the type code for real [numbers](Numbers) and decimal/hex integers. It is returned when retrieving the type of any numeric value using the [`TypeOf`](System.TypeOf) function and can be passed as arguments for [`TypeKind`](System.TypeKind)-typed parameters.

## Remarks
Other than the name might suggest, it is not a type but a constant. If you want to restrict function parameters to accept numbers only, use [`System.Number`](System.Number) instead.

## See also
* [System.NullType](System.NullType)
* [System.ReferenceType](System.ReferenceType)
* [System.BooleanType](System.BooleanType)
* [System.StringType](System.StringType)
* [System.ArrayType](System.ArrayType)
* [System.RecordType](System.RecordType)