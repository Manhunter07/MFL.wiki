Type constructors are comparable to generic types (or type templates) in C++, C# and Delphi. They are however, pre-defined language constructs that have a slightly special syntax.

## Type constructors
### Any
```
any([Type1[, ...]])
```

### None
```
any(Type1[, Type2[, ...]])
```

### Range
```
range(MinValue, MaxValue)
```

### Enum
```
enum(Value1[, Value2[, ...]])
```

### Integer
```
integer([Divisor1[, ...]])
```

### RangeInt
```
rangeint(MinValue, MaxValue[, Divisor1[, ...]])
```

### SizeInt
```
sizeint(Size[, Divisor1[, ...]])
```

### String
```
string([Length])
string([MinLength, MaxLength])
```

### Array
```
array([Dimension1[, ...]])
```

### Record
```
string([FieldName1[, ...]])
```

### Object
```
object(ParentType1[, ...])
```

### Custom
```
custom(AssertFunction1[, ...])
```
