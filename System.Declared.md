## Declaration
```
function Declared(Name: System.String) = \built-in\
```

## Description
The `Declared` [function](Functions) in the [`System`](System) package determines whether or not the identifier is declared in the current program. This includes both qualified and unqualified identifiers. The function returns a [boolean](Booleans) value. It returns either [`True`](System.True) if the identifier with the given name is declared or [`False`](System.False) if it is undeclared.

The function does not work with parameter names. If used inside a function, [constructor](Constructors) or [converter](Converters), `Declared` only checks the global namespace, not the local one. To check if a function has a [parameters](<Function parameters>) with this name, you must access the `Params` local [function helper](<Function helpers>):
```
function Foo1(Arg) = Declared("Arg") \returns False\
function Foo2(Arg) = Has(Params, "Arg") \returns True\
```
For this reason you cannot use `Declared(...)` on function helpers like `Params`, `Args` and `Caller`.