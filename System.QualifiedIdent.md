## Declaration
```
type QualifiedIdent = custom(func Value: string ret \built-in\)
```

## Description
> **See also:** [_Identifiers_](Identifiers)

The `QualifiedIdent` type in the [`System`](System) package represents the a constraint for qualified (full) object names, including the full chain of namespaces. Allowed values are [strings](Strings) that can be used as valid identifiers for objects including name path delimeters, spaces and [string identifiers](<Dynamic identifiers>) (_qualified identifiers_).

## Remarks
_Qualified identifiers_ may contain dots, spaces or string identifiers and are therefore a superset of _unqualified identifiers_. To only support unqualified identifiers, use [`Identifier`](System.Identifier).