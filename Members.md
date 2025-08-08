Members are sub-values for existing values. Their possible key and value types depend on the data type of their parent value. Members are, dependent on their parent value, often called either _characters_ (for [strings](Strings)), _elements_ (for [arrays](Arrays)) or fields (for [records](Records)). Members are accessed by their key which is usually called an _index_ (for strings and arrays) or an [_identifier_](Identifiers) (for records). They are separated from the parent value by a dot `.` and indicate which member is to be accessed. A value link can only point to a single member, slicing is not supported.

Not all values can have members. Data types which consist or support members are called [_structured types_](https://en.wikipedia.org/wiki/Structured_type). The member count of a value is ussually called its _length_. That is a positive integer value indicating the amount of members a value has. For empty values (`""`, `[]`, `{}`), this is always `0`.

## Data types
As earlier described, member keys and their possible value types depend on the data type of their parent. Below is a type matrix as an overview for key/value types for different data types of parent values.

Data type | Member key type                                      | Member value type
---       | ---                                                  | ---
String    | [Positive integer](System.PosInt) number             | [Single-character](System.Char) string
Array     | [Positive integer](System.PosInt) number             | Any value
Record    | [Non-qualified identifier](System.Identifier) string | Any value

[_Null_](System.Null) values, [references](References), [booleans](Booleans) and [numbers](Numbers) do not have members and thus, are not mentioned in this listing.

## Working with members
You can use the [`Length`](System.Length) function to get the _length_ (amount of members) of a string, array or record value:
```
Length("Hello, friend") \returns 13\
Length([4.12, "Yes", @Foo]) \returns 3\
Length({FirstName = "John", LastName = "Smith"}) \returns 2\
```
As this function does not work recursively, it counts `1` for each direct member, regardless of that member's own length:
```
Length([1, [2.0, 2.5], 3]) \returns 3\
Length({Name = "Peter", Children = [{Name = "Boby"}, {Name = "Leyla"}]}) \returns 2\
```

You can also get a value's member keys and values as an array using the [`Keys`](System.Keys) (for strings, arrays and records) and [`Values`](System.Values) (for records) functions:
```
const Str = "How are you?"
Keys(Str) \returns [0, 1 ... 10, 11]\

const Arr = [3.1, 99.4, 1.6, 27]
Keys(Arr) \returns [0, 1, 2, 3]\

const Rec = {Name = "Michael", Age = 46, Hobbies = ["Football", "Hiking"]}
Keys(Rec) \returns ["Name", "Age", "Hobbies"]\
Values(Rec) \returns ["Michael", 46, ["Football", "Hiking"]]\
```

In order to check if a value contains a member, there are the [`Has`](System.Has) (for keys) and [`Contains`](System.Contains) (for values) functions:
```
const Shapes = {Triangle = 3, Rectangle = 4}

Has(Shapes, "Triangle") \returns True\
Has(Shapes, "Pentagon") \returns False\

Contains(Shapes, 4) \returns True\
Contains(Shapes, 1) \returns False\
```

## Keys
### Indices
Indices are numeric integer keys consistently starting at `0` and ascending upwards to `Length(Value) - 1`. As strings and arrays are ordered, this means that all possible keys are known once the member count of a value is known.

### Identifiers
Identifiers are case-insensitive string keys that support only valid identifier characters. Invalid characters can be injected via [dynamic identifiers](<Dynamic identifiers>), but they should not because it makes the accessing of members coding- and processing-intensive. Identifiers are matched case-insensitively and could be hashed on ocasion, leaving rare potential for false matches.