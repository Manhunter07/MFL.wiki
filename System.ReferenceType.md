## Declaration
```
const ReferenceType = 1
```

## Description
The `ReferenceType` [constant](Constants) in the [`System`](System) package represents the type code for [referenced](References) [variables](Variables), [functions](Functions) and [types](Types). It is returned when retrieving the type of such references using the [`TypeOf`](System.TypeOf) function and can be passed as arguments for [`TypeKind`](System.TypeKind)-typed parameters.

## Remarks
Other than the name might suggest, it is not a type but a constant. If you want to restrict function parameters to accept references only, use [`System.Reference`](System.Reference) instead.

## See also
* [System.NullType](System.NullType)
* [System.BooleanType](System.BooleanType)
* [System.NumberType](System.NumberType)
* [System.StringType](System.StringType)
* [System.ArrayType](System.ArrayType)
* [System.RecordType](System.RecordType)