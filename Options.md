Options define the compiler's behaviour in certain ways. They can be defined at runtime using the special `opt` statement. Each option has an initial value and can be changed to a individual set of alternative values. Option names are no evaluable identifiers to be used in standard code and can therefore not be accessed from outside `opt` statements.

The generic syntax for these statements goes as follows:
```
opt OptionName = Value
```
The option name must be one of these pre-defined compiler option names. Custom option names are not supported and any other names will cause an exception. Each option supports a strictly-defined set of values or value types it can have. Unsupported values can cause exceptions.
Defines whether warnings are to be shown. If set to `False`, warnings will be ignorred
Defines whether the compiler should try to optimize the code at some places without
Name               | Description | Type            | Supported values                                                         | Default
---                | ---         | ---             | ---                                                                      | ---
`Warnings`         |             | `Boolean`       | `True` or `False`                                                        | `True`
`Optimization`     |             | `Boolean`       | `True` or `False`                                                        | `True`
`Allowed`          |             | `Integer` array | Array of integers from `0` to `15`                                       | `[0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15]`
`InitialType`      |             | `Integer`       | `ReferenceType`, `NumberType`, `StringType`, `ArrayType` or `RecordType` | `NumberType`
`PackagePaths`     |             | `String` array  | Any                                                                      | `[]`
`ExceptionManager` |             | Reference       | Variable, function or type with constructor                              | `Nil`

Remember to only override these options when really needed. It is often enough to simply alter a function or existing code. Use `opt` statements with caution!