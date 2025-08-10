## Declaration
```
function CallStack: array = \built-in\
```

## Description
The `CallStack` [function](Functions) in the [`System`](System) package returns the current outside-itself function call stack at the moment of evaluation. It is an empty array (`[]`) if called from outside a function and contains the full call stack as a [reference]<References> array if called from inside. The stack order is from the outside to the inside with the most recent call last. Each object from the call stack is returned as a reference inside the returned array (if possible, otherwise [`Nil`](System.Nil) is returned) with the exception of the `CallStack` function itself which is left out.

## Remarks
* `CallStack` does not return a reference to itself when it is called
* You may use the `Caller` [function helper](<Function helpers>) to get the caller function (or [`Nil`](System.Nil)) of the current function.

## See also
* [System.CallDepth](System.CallDepth)