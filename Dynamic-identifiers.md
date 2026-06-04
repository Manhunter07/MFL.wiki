Dynamic [identifiers](Identifiers) are a distinct language feature that allow the access of [members](Members) or declarations within a namespace by a dynamic value. That value is evaluated at runtime and must be a string. Leading and trailing spaces are ignored for qualified but not ignored for unqualified identifiers. This allows the declaration and access of for example [record](Records) fields containing spaces or other unsupported identifier characters. In [function](Functions) declarations, they can be used as parameter names and in record [type](Types) declarations, they can be used for field names.

## String identifiers
The easiest and most simple kind of dynamic identifiers are _string identifiers_. They consist of a single [string](Strings) literal instead of a plain identifier and are evaluated at compile-time, thus actually not behaving "dynamically". The following two identifiers are identical:
```
System.Char
System."Char"
```
They both link [`System.Char`](System.Char). Such constructs are only available in standard expressions and not for type arguments or [function parameters](<Function parameters>).

## Dynamic identifiers
Real _dynamic_ identifiers are evaluated at runtime, allowing for identifiers to be unknown at compilation. It also allows for identifiers with spaces and other unsupported characters in record fields:
```
const Bruce = {("Second name") = "Willis"}
Bruce.("Second name") \returns: "Willis"
```
As seen here, dynamic identifiers use [parentheses](Parentheses) to distinguish themselves from static identifiers. They can have any valid expression inside that results in a string value:
```
{("This is %g field for %s" % ([1] + Flatten([[["fun"]]]))) = 0.514}
\returns: {"This is 1 field for fun" = 0.514}\
```
Non-string keys are not allowed for records and will result in an exception on declaration. They can only be used as [array](Arrays) or [string](Strings) indices.