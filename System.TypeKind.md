## Declaration
```
type TypeKind = enum(System.NullType, System.ReferenceType, System.BooleanType, System.NumberType, System.StringType, System.ArrayType, System.RecordType)
```

## Description
The `TypeKind` enumeration type in the [`System`](System) package represents the a numeric constraint for any value-data types. Allowed values are all type-kind constants declared in the `System` package or their [`positive integer`](System.PosInt) values. To get the numeric data type of a value, pass it to the [`TypeOf`](System.TypeOf) function. It returns one of seven type-kind constants supported by this type (see [here](System.TypeOf#description) for a complete list).

## See also
* [System.NullType](System.NullType)
* [System.ReferenceType](System.ReferenceType)
* [System.BooleanType](System.BooleanType)
* [System.NumberType](System.NumberType)
* [System.StringType](System.StringType)
* [System.ArrayType](System.ArrayType)
* [System.RecordType](System.RecordType)