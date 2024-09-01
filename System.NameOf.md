## Declaration
```
function NameOf(Obj: ref): System.Identifier = \built-in\
```

## Description
The `NameOf` [function](Functions) in the [`System`](System) package allows the determination of an object's name (identifier). The result will be a [string](Strings) without spaces or special characters (supported by [`Identifier`](System.Identifier)). The argument is supposed to be a reference to the object whose name should be returned. Supported are all addressable objects ([variables](Variables), functions and [types](Types)). Non-addressable objects like [constants](Constants) are not supported as arguments. There is no way to determine their name at runtime due to compiler optimizations.

### Anonymous functions
References to [anonymous functions](Statements#anonymous-functions) (those constructed by the `func`-`ret` statement are supported, but return an empty string (`""`). They will however not raise an [exception](Exceptions) or behave differently. This also poses the easiest way of finding out if a function passed as an argument for example is a named (declared) or an unnamed (anonymous) one.

## See also
* [System.TypeOf](System.TypeOf)
* [System.ConstructorOf](System.ConstructorOf)
* [System.ConverterOf](System.ConverterOf)