Type in MFL act more like actual _constraints_ rather than real _types_ as known from other languages like Delphi, C++, C# or Java. MFL is not strongly-typed, either. Types in MFL are used for the following procedures:
* Constraining values passed as [function](Functions) arguments
* Constraining values stored in [records](Records) or [arrays](Arrays) passed as function arguments
* Being passed or stored as [references](References)
* Instantiating types via constructors

Values themselves are not actually typed in the sense of declared types. They are instead _data-typed_.

If no type is specified, no type check is performed. This is the equivalent of `any` with no type arguments. There exists **no requirement for typing** anywhere in the language. It is mostly just there as an easy way to avoid passing unsupported values to functions.

## Type groups
All types can be categorized into one (or, rarely some) of six distinct or partially-distincr groups:
* _Sets_ of _supported or unsupported other types_ (ie. `any` or `none` types)
* _Sets_ or _ranges_ of _supported values_ (ie. `enum` or `range` types)
* _Numeric_ types (ie. `integer` or `rangeint` types)
* _Structured_ types (ie. `string` or `array` types)
* _Field_ types (ie. `record` or `object` types), a subset of _structured_ types
* _Reference_ types

Some types (ie. `rangeint`-declarations) combine multiple of these categories in one type.

## Type declarations
> **See also:** _[Type constructors](<Type constructors>)_

Type instances are created with a type name and a type constructor. The type constructor (not to be mistaken for _constructors_ for types) may have a supported number of arguments and is used as part of the type declaration syntax. You declare types using the `type` keyword. The type name is used for later reference. This must be followed by an equals sign and a type constructor with optional arguments. A general type declarration looks as follows:
```
[local ]type TypeName = typeconstructor([arg[, ...]])
```

Some type constructors require arguments, some support them and some do not allow them. Type construction arguments are defined in parentheses while named arguments are not supported here. If no arguments are to be used, parentheses may be omitted. The kind of the argument, its notation and its meaning depend on the type constructor used. Constants can be declared [_locally_](<Local declarations>).

### Examples
This is how an integer type is declared:
```
type MyInt = integer
```
If your integer is supposed to be dividable by not just `1` but also `2` (thus, is considered _even_), you must declare it this way:
```
type MyEvenInt = integer(2)
```
If that even integer shall be dividable also by `3` (thus, making it integer-dividable by `1`, `2` and `3`), you would have to declare it like this:
```
type MySuperInt = integer(2, 3)
```

## Constructors
> **Main article:** _[Constructors](Constructors)_

## Converters
> **Main article:** _[Converters](Converters)_

## Parameter types
> **See also:** _[Function parameters](<Function parameters>)_

## Type references
> **Main article:** _[References](References)_
