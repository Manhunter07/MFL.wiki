## Declaration
```
function TypeOf(Value): System.TypeKind = \built-in\
```

## Description
The `TypeOf` [function](Functions) in the [`System`](System) package allows the determination of a value's data type. The result will be a [positive integer](System.PosInt) value between `0` and `6`, supported by [`TypeKind`](System.TypeKind). You find a list of possible return values below.

### Type kinds
This function returns one of seven value-type kinds declared as constants in the `System` unit.

Value | Type kind contant                       | Data type
---   | ---                                     | ---
`0`   | [`NullType`](System.NullType)           | [Null](System.Null) values
`1`   | [`ReferenceType`](System.ReferenceType) | [Reference](References)
`2`   | [`BooleanType`](System.BooleanType)     | [Boolean](Booleans)
`3`   | [`NumberType`](System.NumberType)       | [Number](Numbers)
`4`   | [`StringType`](System.StringType)       | [String](Strings)
`5`   | [`ArrayType`](System.ArrayType)         | [Array](Arrays)
`6`   | [`RecordType`](System.RecordType)       | [Record](Records)

## See also
* [System.NameOf](System.NameOf)