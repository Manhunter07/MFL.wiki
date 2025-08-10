> **Do not confuse with:** [_System.Null_](System.Null) which represents an untyped empty value

## Declaration
```
const Nil = \built-in\
```

## Description
The `Nil` [constant](Constants) in the [`System`](System) package represents an unassigned [reference](References). It is used to initialize (or reset) a reference value to an empty value.

Since there is no other representation for the value of this constant, it is always returned as name. Unlike normal reference values, `Nil` cannot be de-referenced. Like all constants, `Nil` itself cannot be addressed. As a reference, it does not support members and is supported only by reference types. Like all references, `Nil` also does not support any operations performed by operators except for `?` and `?:`, including `+`, `-` or `~`. Using it in [absolute bars](<Absolute bars>) will cause an exception, too.

## Remarks
This constant represents a _falsy_ value for the reference data type. See [_Boolean evaluation_](<Boolean evaluation>) for more details. Since `Nil` is still a reference (though an unassigned one), `TypeOf(Nil)` will still return [`ReferenceType`](System.ReferenceType).

## See also
* [System.Assigned](System.Assigned)