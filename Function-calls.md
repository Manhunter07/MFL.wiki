When a [function](Functions) has been declared, calling such is done by its identifier, similar as with any other declared object. If one or more argument(s) shall be passed to the call, they can be passed separated by commas within [parentheses](Parentheses). If a function does not require arguments for call, parentheses are optional. Arguments are stored in memory per-[parameter](<Function parameters>) for each call.

```
Error
Error()
Error("Failed")
Sin(1)
Cos(4 * (Pi + 0.2))
Index("c", "Lorem ipsum dolor sit amet, consetetur sadipscing elitr")
```
Functions can be called anywhere where dynamic values are allowed. This includes other function bodies, the body of the same function (_recursion_), parameter fallback values of other functions or initial values of variables for example.

# Named arguments
You can explicitely name arguments as well, allowing to leave out non-trailing optional arguments or to change their order. After a named argument there cannot follow any ordered arguments. Named arguments cannot be passed to variable argument parameters.
```
function Foo(A, B = 5, C) = \...\

Foo(1, 2, 3)      \Calls Foo with A=1, B=2, C=3\
Foo(1, C = 6)     \Calls Foo with A=1, B=5, C=6\
Foo(C = 6, A = 4) \Calls Foo with A=4, B=5, C=6\
```

# Spreading arguments to multiple parameters
> **Main article:** [_Spreading_](<Spreading>)

You can spread structured values uppon multiple parameters when calling a function. This is called _spreading_ and allows the passing of an undefined amount of arguments to a function. Supported values are [records](Records) and [arrays](Arrays). [Strings](Strings) can be spreaded, too, but are implicitely converted to an array of [characters](System.Char) and their characters then passed as arguments.

Spreading arrays uppon function parameters defines the arguments by their corresponding array index, whereas when spreading a record, the field names are used as target parameter names and their values as arguments. If the length of an array is below the minimum or above the maxumum argument count of the function, an exception is raised. The same goes for the case of the record field names not matching the parameter names.

# Recursion
If a function is called recursively by itself, each call contains an own set of arguments that can be accessed only by the current call instance, equally as when calling a different function inside a function's body. It is your job to prevent a function from being called by itself with identical arguments. In an emergency, you can prevent infinity calls by setting the `MaxCallDepth` [option](Options) to something less.