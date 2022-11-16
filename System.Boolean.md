## Declaration
```
type Boolean = enum(System.False, System.True)
constructor Boolean(Value) = \built-in\
```

## Description
The `Boolean` type in the [`System`](System) package represents the a constraint for [booleans](Booleans) values. Allowed values are either [`False`](System.False) or [`True`](System.True). Booleans are used for binary decision making as well as to display the correctness of a term.

Similarly to the [`null`](System.Null) value type, booleans only allow a pre-defined set of values that are represented as unresolvable constants.

### Operator compatibility
Boolean [operators](Operators) like `~=`, `?=` or `^=` return boolean values. Anything returned by them is considered a value supported by this type. The `?` operator might return `-1` in some cases and can therefore not be used to construct the argument for a `Boolean`-typed parameter.

### Constructor
The `Boolean` type has an intrinsic [constructor](Constructors) defined in the same package. It returns `True` if the value for non-empty values, or `False` for empty values. A possible declaration of this constructor could be:
```
constructor Boolean(Value) = if Value then True else False
```
The constructor could also be described as:
```
constructor Boolean(Value) = Value ?= True
```
Another possible way to write this would be:
```
constructor Boolean(Value) = |?Value|
```

## See also
* [System.BooleanType](System.BooleanType)
* [Boolean evaluation](<Boolean evaluation>)