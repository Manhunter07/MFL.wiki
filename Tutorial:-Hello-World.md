In this tutorial you will learn how to use MFL to create the most simple, but perhaps most iconic kind of program: A so-called _Hello World_ application. Its purpose is nothing more but to return (and preferrably also, print) the text _Hello World_ as output. In order to make it a bit more complicated, we will however also introduce a few other nice things we can do with out _Hello World_ text.

## Chosing the most senseful data type
In order to print out written text, we should use the [string](Strings) data type. We can insert a direct string value into an expression by using the string notation (double quotes). The string representation of _Hello World_ would therefore be `"Hello World"`, that creates an anonymous string constant of the length 11.

## Returning a value
Since our program should return a value, we should enter a the string as a simple expression for the compiler. In that case we would not use any keyword in the beginning, but only the string notation. Doing that returns the string value `"Hello World"` for the application.

## Using a named constant
> **See also:** [_Constants_](Constants)

Instead of using an unnamed constant (direct value) of a string, we can also declare a (named) string constant and return it later. We could then use the same value twice or more without having to type it again each time. Declaring a constant with the name _HelloWorld_ is done with an additional command before the final output that starts with the `const` keyword, followed by an equal sign and the value (in this case, `"Hello World"`):
```
const HelloWorld = "Hello World"
```
We then need to use that constant instead of our direct value to be returned:

```
HelloWorld
```

## Using concatenation
> **See also:** [_Operators#Strings_](Operators#Strings)

Strings can be concatenated by using the addition [operator](Operators) (plus, `+`). Subtraction and other common operations not possible for strings. If we now declare two different constants for the words _Hello_ and _World_, we can build a new, combined string out of them:
```
const Hello = "Hello"
const World = "World"
```
We can now simply build our own _Hello World_ using these named constants and a space in between:
```
Hello + " " + World
```
This will return `"Hello World"` as well.

## Using the built-in function `Join`
Instead of concatenating three strings together, we may also just _join_ them using the (built-in) [`Join`](System.Join) [function](Functions) from the [`System`](System) package. Since it is in the `System` package and we have no own identifier declared with this name, we do not need to use its qualified name `System.Join`, but simply its (unqualified) identifier `Join`. As arguments, this function takes an [array](Arrays) of strings plus a single string which is _stuffed_ between the elements of the first argument. If the second argument is omitted, the elements are concatenated without anything in between.
In this case, we need an array with `Hello` and `World` as elements for the first argument and a string containing a space for the second argument. Just like a string, an array can also be created in-line using the array notation (surrounded by brackets, separated by comma): `[Hello, World]`. For the second argument, we use a string with a space as its only character: `" "`.

Combining these things with the `Join` function will give us this expression, that will, just like the previous ones, also return us _Hello World_:
```
Join([Hello, World], " ")
```