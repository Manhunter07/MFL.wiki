## Examples
This way we can return the name of a function without explicitely mentioning it in the code (using [`System.NameOf`](System.NameOf)):
```
function MyName = NameOf(Self) \returns "MyName"\
```
For var-arg functions we can determine the amount of arguments passed (using [`System.Length`](System.Length)):
```
function GetCount(Arg &&) = Length(Args)
```