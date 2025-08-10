## Declaration
```
function CallDepth: System.PosInt = \built-in\
```

## Description
The `CallDepth` [function](Functions) in the [`System`](System) package returns the current outside-itself function call depth at the moment of evaluation. It is `0` if called from outside a function and `1` or greater if called from inside. Each object from the call stack is added into the returned number with the exception of the `CallDepth` function itself which is left out.

## Remarks
* The result of this function is identical to the expression `Length(CallStack)`
* `CallDepth` does not count the call to itself for its result value
* You may use the `Caller` [function helper](<Function helpers>) to get the caller function (or [`Nil`](System.Nil)) of the current function

## See also
* [System.CallStack](System.CallStack)