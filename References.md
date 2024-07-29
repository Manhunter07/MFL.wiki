References are pointer values that address either a [variable](Variables), [function](Functions) or [type](Types). Their value can be a reference to either a declared variable, a declared function, a declared type or an [anonymous function](Statements#anonymous-functions).

Unassignd references are represented by the special value of [`Nil`](System.Nil). Such cannot be de-referenced: de-referencing an unassigned reference causes an exception.

## Creating a reference
Syntactically, references are created in three different ways:
* References to declared (named) addressable objects (like variables) are created using the `@` symbol in front of the identifier:
  ```
  @MyVar
  @System.TypeOf
  @RoundRange
  ```
  This procedure is called _addresing_ and is the most common way of creating a reference.
* References to anonymous functions are created using the `func`-`ret` [statement](<Statements>):
  ```
  func A, B ret A + B
  func |S|: string(256) ret -S
  func X, N: Number = 1 ret X ^ N
  ```
* References to anonymous types are created using the `@` symbol in front of a [type constructor](<Type constructors>):
  ```
  @string
  @enum(Null, True)
  @record(X, Y, Z)
  ```

In addition to that, there exist a few special functions that return references, like [`ConstructorOf`](System.ConstructorOf) that returns a reference to the constructor of a given type, passed by reference.

## Operators
> **See also:** [_Operators#References_](Operators#References)

### Unary
Operator | Operation
---      | ---
`?`      | Signus

The _signus_ of a reference is `0` for unassigned references (`Nil`) or `1` otherwise.

### Binary
Operator | Operation
---      | ---
`?`      | [Comparison](#Comparison)
`?=`     | Equality

#### Comparison
First operand | Second operand | Result
---           | ---            | ---
`Nil`         | `Nil`          | `0`
`Nil`         | Not `Nil`      | `-1`
Not `Nil`     | `Nil`          | `1`
Not `Nil`     | Not `Nil`      | `0`

The _comparison_ (`?`) of two references returns the comparison result of their _signuses_.
This is `0` for two identical operands, `-1` if only the first operand is unassigned (`Nil`) or `1` if only the second operand is unassigned (`Nil`).

#### Type check
Like any other data type, references support the type compatibility check operator (`?:`). It returns [`True`](System.True) on supported reference types, but also any other type that supports the respected value(s).

## See also
* [System.ReferenceType](System.RefereceType)