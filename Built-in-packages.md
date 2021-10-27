Although you can create and load own packages, the compiler initially links a set of default packages. They provide a basic foundation for a swift start with some essential functionality like console input/output, type conversion or date/time operations. Built-in packages can be [linked](Commands#link) just like normal packages and offer the same kinds of features (except for the [`System`](#System-package) package that is always available). Their [functions](Functions) and other kinds of objects however are usually built-in, too, allowing only minimal debugging and source viewing.

## `System` package
> **Main article:** [_System_](System)

The most fundamental features and essential objects like the [`Boolean`](System.Boolean) type for example are located in the `System` package. It is linked implicitely and contains all the essential features the compiler needs to assemble the application, but also other useful [constants](Constants), functions and [types](Types).

## Other built-in packages
### `Console`
> **Main article:** [_Console_](Console)

### `Library`
> **Main article:** [_Library_](Library)

### `Convert`
> **Main article:** [_Convert_](Convert)

### `Random`
> **Main article:** [_Random_](Random)

### `DateTime`
> **Main article:** [_DateTime_](DateTime)

### `Thread`
> **Main article:** [_Thread_](Thread)

### `Info`
> **Main article:** [_Info_](Info)

### `File`
> **Main article:** [_File_](File)