## Declaration
```
const RecordType = 6
```

## Description
The `RecordType` [constant](Constants) in the [`System`](System) package represents the type code for [records](Records) with any amount, names, types and values of members. It is returned when retrieving the type of any record value using the [`TypeOf`](System.TypeOf) function and can be passed as arguments for [`TypeKind`](System.TypeKind)-typed parameters.

## Remarks
Other than the name might suggest, it is not a type but a constant. If you want to restrict function parameters to accept records only, use the `record` or `object` [type constructor](<Type constructors>) instead.

## See also
* [System.NullType](System.NullType)
* [System.ReferenceType](System.ReferenceType)
* [System.BooleanType](System.BooleanType)
* [System.NumberType](System.NumberType)
* [System.StringType](System.StringType)
* [System.ArrayType](System.ArrayType)