There are a selection of statements available that give you access to features functions cannot solve by now or could not by the time they were introduced. Commands like [`delete`](#delete) could theoretically be solved by normal functions now and might be deleted in the future.
Each command begins with a designated keyword, just like [statements](Statements). The difference between a command and a statement is that a statement is part of an evaluable expression and returns a value. Commands do not return any values and therefore must not be used inside evaluable expressions (_terms_).

## `Resolve`
> **See also:** [Identifiers#Qualified identifiers](Identifiers#qualified-identifiers)

The `resolve` command resolves an identifier and prints the qualified name into the application output stream. Note, that this is not the same as returning a [string](<Values and data types#String>) and or using [`Console.Write`](Console.Write).

## `Show`
> **See also:** [Exporters](Exporters)

## `Delete`

## `Import`
> **See also:** [Aliases](Aliases)

## `Assert`
> **See also:** [Boolean evaluation](<Boolean evaluation>)

## `Link`
> **See also:** [Packages](Packages)

Once fully functional, `link` will import a package into the current namespace whose objects can later be used inside the current program or package. The syntax will be the following:
```
link Package[, NextPackage[, ...]]
```
Multiple packages can be linked in the same command if they are delimeted by a comma.