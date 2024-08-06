## Declaration
```
function ConstructorOf(T: type): function = \built-in\
```

## Description
The `ConstructorOf` [function](Functions) in the [`System`](System) package returns the constructor of a given [type](Types) passed by [reference](References). The argument for the `Obj` parameter must be a type reference. If the type has a declared or implicit constructor, it is returned as reference. If not, the function returns [`Nil`](System.Nil).

## Example
> **See also:** [_System.Split_](System.Split)

A type without a constructor strictly returns `Nil` when passed:
```
type PersonName = record(First, Last, Title)
ConstructorOf(@PersonName) \returns Nil\
```
If we then however declare a constructor, it will be returned as a function-reference:
```
constructor PersonName(FullName: String) = Split(' ', FullName)
ConstructorOf(@PersonName) \returns a reference to the constructor above\
```

## See also
* [System.ConverterOf](System.ConverterOf)
* [System.NameOf](System.NameOf)