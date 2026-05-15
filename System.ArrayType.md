## Declaration
```
const ArrayType = 5
```

## Description
The `ArrayType` [constant](Constants) in the [`System`](System) package represents the type code for [arrays](Arrays) of any length and depth. It is returned when retrieving the type of such any array value using the [`TypeOf`](System.TypeOf) function and can be passed as arguments for [`TypeKind`](System.TypeKind)-typed parameters.

## Remarks
Other than the name might suggest, it is not a type but a constant. If you want to restrict function parameters to accept arrays only, use the `array` [type constructor](<Type constructors>) instead.

## See also
* [System.NullType](System.NullType)
* [System.ReferenceType](System.ReferenceType)
* [System.BooleanType](System.BooleanType)
* [System.NumberType](System.NumberType)
* [System.StringType](System.StringType)
* [System.RecordType](System.RecordType)