## Examples
This way we can return the name of a function without explicitely mentioning it in the code:
```
function MyName = NameOf(Self) \returns "MyName"\
```
For var-arg functions we can determine the amount of arguments passed:
```
function GetCount(Arg &&) = Length(Args)
```