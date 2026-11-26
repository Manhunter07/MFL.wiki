> **Notice:** Although [_absolute bars_](<Absolute bars>) work similar to an operator, they are no subject of this article

There are a bunch of operators available which you might know from the [C](https://en.wikipedia.org/wiki/C_(programming_language)), [Java](https://en.wikipedia.org/wiki/Java_(programming_language)) or many other languages. While most of them work on numbers, booleans, strings and other types might only support a subset. There are unary (one operand) and binary (two operands) operators available. Unary operators are put in front of the value, while binary operators are put between values. The meaning of an operator might vary dependent on their operand count, and while some operators support both unary and binary use, some will only allow either.

Below, you find a table of all operators that are counted as such (thus, are not causing any special behaviour by the compiler and would therefore fall under some kind of _language constructs_). Please note, that [parentheses](Parentheses), commas and dots, absolute bars and thinks like `@` and `#` are not counted as operators and therefore are not listed here.

## References
> **See also:** [_References#operators_](References#operators)

Operator | Unary operation   | Binary operation   | Result type
---      | ---               | ---                | ---
`?`      |                   | Comparison         | Number
`?=`     |                   | Equality           | Boolean
`?:`     |                   | Type compatibility | Boolean

## Booleans
> **See also:** [_Booleans#operators_](Booleans#operators)

Operator | Unary operation   | Binary operation      | Result type
---      | ---               | ---                   | ---
`+`      | Value             | AND concatenation     | Boolean
`-`      | Logical inversion | AND-NOT concatenation | Boolean
`*`      |                   | OR concatenation      | Boolean
`?`      | Signus            | Logical comparison    | Number
`?=`     |                   | Logical equality      | Boolean
`?:`     |                   | Type compatibility    | Boolean

## Numbers
> **See also:** [_Numbers#operators_](Numbers#operators)

Operator | Unary operation | Binary operation    | Result type
---      | ---             | ---                 | ---
`+`      | Value           | Addition            | Number
`-`      | Negation        | Subtraction         | Number
`*`      |                 | Multiplication      | Number
`/`      |                 | Division            | Number
`%`      |                 | Modulo              | Number
`^`      |                 | Exponentiation      | Number
`~`      | Rounding        |                     | Number
`?`      | Signus          | Comparison          | Number
`~=`     |                 | Rounded equality    | Boolean
`?=`     |                 | Arithmetic equality | Boolean
`?:`     |                 | Type compatibility  | Boolean

## Strings
> **See also:** [_Numbers#operators_](Numbers#operators)

Operator | Unary operation | Binary operation               | Result type
---      | ---             | ---                            | ---
`+`      | Value           | Concatenation                  | String
`-`      | Case inversion  |                                | String
`*`      |                 | Duplication                    | String
`/`      |                 | Substring count                | Number
`%`      |                 | Format                         | String
`?`      |                 | Comparison                     | Number
`~=`     |                 | Text case-insensitive equality | Boolean
`?=`     |                 | Text equality                  | Boolean
`?:`     |                 | Type compatibility             | Boolean

## Arrays and records
> **See also:** [_Arrays#operators_](Arrays#operators) and [_Records#operators_](Records#operators)

Operator | Unary operation | Binary operation                              | Result type
---      | ---             | ---                                           | ---
`+`      | Value           | Concatenation / unification / member addition | Array _or_ record
`-`      | Member negation | Member subtraction                            | Array _or_ record
`*`      |                 | Member multiplication                         | Array _or_ record
`/`      |                 | Member division                               | Array _or_ record
`%`      |                 | Member modulo                                 | Array _or_ record
`^`      |                 | Member exponentiation                         | Array _or_ record
`~`      | Member rounding |                                               | Array _or_ record
`?`      | Member signus   | Member comparison                             | Number (unary), array _or_ record (binary)
`~=`     |                 | Member rounded/case-insensitive equality      | Boolean
`?=`     |                 | Member equality                               | Boolean
`?:`     |                 | Type compatibility                            | Boolean

Member operations are operations which are invoked on each member. In binary operations, they are invoked with the corresponding counterpart of the other operand. This is either the element with the same index for arrays or the field with the name of same for records.

If a member is only found in the first operand, no operation is performed and the result will simply contain that value. If a member is only found in the second operand, the operation will be invoked unarily, and will fail if unsupported.

Each value type supports a type compatibility operator. It checks if a type passed by reference as second operand supports the value passed as first operand. It returns a boolean value and requires two operands: a value of any type and a reference to a declared or an anonymous type.

## Null values
> **See also:** [_System.Null_](System.Null)

The `Null` constant (and all objects that have `Null` as value) are not compatible with any operators (unary or binary) except for the type check operator (`?:`). Using a different operator uppon them will cause an exception, since they do not represent any data type from MFL, but are placeholders for empty values. It is therefore important that functions should not return `Null` unless they are intended to stand alone.

## Precedences
Different operators may vary in their precedence, too. This is the kind of _importance_ an operator has for the evaluation of an expression. The higher its precedence, the earlier it is invoked. If a chain of operands all shares the same operator or different operators with the same precedence, the expression is evaluated _from left to right_ meaning that it starts with the first operand and uses that result as first operand for the next operation, and so on.

Precedences do not change dependent on the amount of operators. An operator will therefore always have the same precedence, independently from whether you use it unarily or binarily.

Below, you find a list of all precedences and the operators that have them. _Top_ means that it is the first to be evaluated inside an expression, _bottom_ means it is the last. The table is ordered sequencially.

Precedence | Operators
---        | ---
Top        | `~` `?`
High       | `^`
Medium     | `*` `/` `%`
Low        | `+` `-`
Bottom     | `~=` `?=` `?:`

## Considerations
These operators are not implemented, yet, but are considered for future implementation.

Operator | Description
---      | ---
`?<`     | Less than
`?>`     | Greater than
`/=`     | Not equal