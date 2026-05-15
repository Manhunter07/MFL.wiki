Function helpers are special pre-defined objects that are only available when declaring a [function](Functions), including special function types like [constructors](Constructors) and [converters](Converters).

## Helpers
### `Self`
```
function Self: function = \built-in\
```
If the function is a constructor or a converter, `Self` returns a reference to the type. Otherwise, it returns a reference to the function.

### `VarArg`
```
const VarArg = \built-in\
```
Equals [`True`](System.True) if the current function is [variadic](https://en.wikipedia.org/wiki/Variadic_function), otherwise [`False`](System.False).

### `IsConstructor`
```
const IsConstructor = \built-in\
```
Equals `True` if the current function is a constructor for a type, otherwise `False`.

### `IsConverter`
```
const IsConverter = \built-in\
```
Equals `True` if the current function is a converter for a type, otherwise `False`.

### `Params`
```
const Params: array = \built-in\
```
Equals an [array](Arrays) value of [records](Records) consisting of the following fields:
* `Name: string`: Parameter identifier
* `VarArg: Boolean`: Vararg flag
* `T: type`: Parameter type
* `Default`: Fallback value

### `Args`
```
function Args: record = \built-in\
```
Returns a record with a field for each call argument. The field identifiers are the parameter name whereas the field values are their values. Any defined or fallback argument are listed, including all vararg parameters.

### `Caller`
```
function Caller: function = \built-in\
```
Returns a reference to the function that called this function, if available. If the function would be called from the bare program or package, `Caller` returns [`Nil`](System.Nil). Otherwise, the result is identical to the last element from the result of the [`CallStack`](System.CallStack) function.

## Examples
This way we can return the name of a function without explicitely mentioning it in the code (using [`System.NameOf`](System.NameOf)):
```
function MyName = NameOf(Self) \returns "MyName"\
```
For var-arg functions we can determine the amount of arguments passed (using [`System.Length`](System.Length)):
```
function GetCount(Arg &&) = Length(Args)
```