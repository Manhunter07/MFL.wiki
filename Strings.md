> **See also:** [_Type constructors#Strings_](<Type constructors#Strings>)

Strings are concatenated (ordered lists of) characters. All strings are Unicode-encoded and run on platform-default multi-byte chars. Strings can have any length and support all printable and non-printable characters. They are internally represented as [https://en.wikipedia.org/wiki/Null-terminated_string](null-terminated) [UTF-16](https://en.wikipedia.org/wiki/UTF-16) character string. Like [numbers](Numbers) or [references](References), strings belong to the group of core data types and can be directly written in source code.

## Literals
String literals are static (unnamed) string constants. They are enclosed by double quotes (`"`) and may contain any printable characters. Double-quote characters can be inserted by an escape sequence using two double quotes after one another: `""`. Non-printable characters cannot be notated in string literals, they require an expression to be inserted.
