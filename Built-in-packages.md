Although you can create and load own packages, the compiler initially links a set of default packages. They provide a basic foundation for a swift start with some essential functionality like console input/output, type conversion or date/time operations. Built-in packages can be [linked](Commands#link) just like normal packages and offer the same kinds of features (except for the [`System`](#System-package) package that is always available). Their [functions](Functions) and other kinds of objects however are usually built-in, too, allowing only minimal debugging and source viewing.

## `System` package
> **Main article:** [_System_](System)

The most fundamental features and essential objects like the [`Boolean`](System.Boolean) type for example are located in the `System` package. It is linked implicitely and contains all the essential features the compiler needs to assemble the application, but also other useful [constants](Constants), functions and [types](Types).

## Other built-in packages
### `System.Console`
> **Main article:** [_System.Console_](System.Console)

This package offers access to the system console in console apps, like functions for buffered [reading](System.Console.Read) and [writing](System.Console.Write) within the console window.
Only available if the program is compiled as a [console application](https://docwiki.embarcadero.com/RADStudio/Athens/en/Console_Applications).

### `System.Library`
> **Main article:** [_System.Library_](System.Library)

### `System.Math`
> **Main article:** [_System.Math_](System.Math)

This package offers mathematical routines for calculation and data analysis.

### `System.Convert`
> **Main article:** [_System.Convert_](System.Convert)

This package offers conversion routines between the data types, like an explicit [`ToString`](System.Convert.ToString) function that tries to convert a given value to its [string](Strings) representation.

### `System.Random`
> **Main article:** [_System.Random_](System.Random)
This package offers access to randomization functions, like a [`Randomize`](System.Random.Randomize) function to randomize the seed in an application.

### `System.DateTime`
> **Main article:** [_System.DateTime_](System.DateTime)

This package offers data types and supporting routines to work with dates and times, like a [`DateTime`](System.DateTime.DateTime) type.

### `System.Thread`
> **Main article:** [_System.Thread_](System.Thread)

This package offers basic threading capabilities, like getting information on the current thread or executing asynchronous tasks.

### `System.RegEx`
> **Main article:** [_System.RegEx_](System.RegEx)

This package offers routines that help dealing with regular expressions.

### `System.JSON`
> **Main article:** [_System.JSON](System.JSON)

This package offers routines that add JSON support to an application, like converting a JSON string to a [record](Records).

### `System.Info`
> **Main article:** [_System.Info_](System.Info)

This package offers run-time information on declared objects like types. These include routines to get declared names or other information at run-time.

### `System.File`
> **Main article:** [_System.File_](System.File)

This package offers routines for working with files, like loading a file into memory or saving a file on the drive.

### `System.Message`
> **Main article:** [_System.Message_](System.Message)

This package offers simple messaging capabilities between objects within a running instance.