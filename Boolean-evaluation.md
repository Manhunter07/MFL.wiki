This article describes the way, MFL asserts _truthy_ and _falsy_ values. Although this might remind of the [`True`](System.True) and [`False`](System.False) constants, they are not the only _truthy_ or _falsy_ values and thus only losely connected to this topic.

Boolean evaluation of [boolean](Booleans) and non-boolean is used in a variety of situations, including `if`-`then`-`else` or `case`-`of`-`then`-`else` statements, in comparisons with the `?` operator or in the `assert` command. Unlike many weakly-typed languages like JavaScript, MFL although treating these values as _falsy_ or _truthy_ does not auto-convert them into each other, thus does not end up with logical inconsistencies: There is no implicit conversion between data types unless you declare a [converter](Types#Converters).

The reason that _truthy_ and _falsy_ values exist is simple: In duck-typed languages, it is often pointless to expect the programmer to convert all values to boolean, if one could simply also accept non-booleans in for example conditional statements. This saves both coding time, execution time and characters, as we will see below.

## _Truthyness_
_Truthyness_ describes the state of being interpreted as an assigned, non-empty and true-like value. Generally speaking, **values are considered to be _truthy_ if they are not explicitely defined as _falsy_**. This means that unlike a _falsy_ value which is explicitely defined for each data type, _truthy_ values are simply considered to be any values other than these. This includes `True`, but also non-[`Nil`](System.Nil) [references](References), non-zero [numbers](Numbers) and non-empty [strings](Strings) and other [structures](System.Struct). Note that since _Null_ values only have [`Null`](System.Null) as possible state, there exists no _truthy_ value for them, as `Null` will always evaluate to _falsy_.

## _Falsyness_
_Falsyness_ describes the state of being interpreted as an unassigned, empty or false-like value. Unlike the set of _truthy_ values, the set of _falsy_ ones can be clearly defined and is finite. The following values are treated as _falsy_ by the compiler during evaluation.

Data type          | _Falsy_ value(s) | Description
---                | ---              | ---
_Null_ values      | `Null`           | Since `Null` is the only possible value here, null values are always _falsy_
References         | `Nil`            | Unassigned references are treated as _falsy_
Booleans           | `False`          | While `True` is considered _truthy_, `False` is considered _falsy_
Numbers            | `0`              | Floating-point numbers that are considered as zero are treated as _falsy_
Strings            | `""`             | Strings with a length of zero characters are considered _falsy_
[Arrays](Arrays)   | `[]`             | Arrays with a length of zero elements are considered _falsy_
[Records](Records) | `{}`             | Records without fields are treated as _falsy_

Strings with only spaces or null-characters, arrays with only _falsy_ values as elements and records with only _falsy_ values as field values are not _falsy_. For _structured_ values (strings, arrays, records), _falsy_ values are only those with a [member](Members) count (_length_) of `0`.

## See also
* [System.Assigned](System.Assigned)
* [System.Length](System.Length)