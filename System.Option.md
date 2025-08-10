## Declaration
```
function Option(Name: System.Identifier) = \built-in\
```

## Description
The `Option` [function](Functions) in the [`System`](System) package returns the then-current value of a [compiler option](Options). The option name (identifier) must be passed as a [string](Strings) argument that is a valid identifier. The result type depends on the option specification.

## Remarks
* As in the `opt` command, option identifiers are matched case-insensitively
* If the identifier passed as `Name` is not a valid option identifier, an exception is raised

## See also
* [System.Declared](System.Declared)