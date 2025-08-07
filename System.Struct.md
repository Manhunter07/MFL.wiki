## Declaration
```
type Struct = any(string, array, record)
```

## Description
The `Struct` type in the [`System`](System) package represents the a constraint for structured types, those being types whose supported values can contain sub-values, so-called [_members_](Members). These include [strings](Strings), [arrays](Arrays) and [records](Records). Unsupported are any [references](References), [booleans](Booleans) and [numbers](Numbers).