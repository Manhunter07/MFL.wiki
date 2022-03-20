Although you can create and load own packages, the compiler initially links a set of default packages. They provide a basic foundation for a swift start with some essential functionality like console input/output, type conversion or date/time operations. Built-in packages can be [linked](Commands#link) just like normal packages and offer the same kinds of features (except for the [`System`](#System-package) package that is always available). Their [functions](Functions) and other kinds of objects however are usually built-in, too, allowing only minimal debugging and source viewing.

## `System` package
> **Main article:** [_System_](System)

The most fundamental features and essential objects like the [`Boolean`](System.Boolean) type for example are located in the `System` package. It is linked implicitely and contains all the essential features the compiler needs to assemble the application, but also other useful [constants](Constants), functions and [types](Types).

## Other built-in packages
### `System.Console`
> **Main article:** [_System.Console_](System.Console)

### `System.Library`
> **Main article:** [_System.Library_](System.Library)

### `System.Convert`
> **Main article:** [_System.Convert_](System.Convert)

### `System.Random`
> **Main article:** [_System.Random_](System.Random)

### `System.DateTime`
> **Main article:** [_System.DateTime_](System.DateTime)

### `System.Thread`
> **Main article:** [_System.Thread_](System.Thread)

### `System.Info`
> **Main article:** [_System.Info_](System.Info)

### `System.File`
> **Main article:** [_System.File_](System.File)