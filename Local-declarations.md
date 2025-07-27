For the exclusive use within a file, an object can be marked as _local_. This applies to:
* [Constants](Constants)
* [Variables](Variables)
* [Functions](Functions)
* [Types](Types)

Members of values cannot be _local_. Neither can there be both a _local_ and a non-_local_ version of an object.

## Declaration
To declare a _local_ object, simply add the keyword ˋlocalˋ in front of the standard declaration:
```
local const Days = ["Mon", "Tue", "Wed", "Thu", "Fri", "Sat", "Sun"]
local function CurrentDay = Days.(System.DateTime.DateTimeRec(System.DateTime.Current).Weekday)
local type Day = enum(spread Days)
```

## Remarks
When trying to access a _local_ identifier from outside, a run-time error occurs. [`Declared`](System.Declared) returns true on local identifiers. To check if an identifier is _local_, use [`IsLocal`](System.IsLocal).

## Constructors and converters
A constructor inherits the both name and visibility from its referred type. If a type is declared as _local_, both its constructor and converter routines (if present) are _local_, too. You cannot therefore declare a _local_ constructor or converter for a non-_local_ type and vice versa.