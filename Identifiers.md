Identifiers in the sense of programming are names that declared entities from within the current scope can be reached by. The represent the declared names of objects such as packages, constants, variables, functions or similar entities.

## Restrictions
### Explaination
When declaring an object, its identifier(s) must follow the restrictions put uppon them by the architecture of the programming language. MFL follows the same naming restrictions as most other object-oriented or imperative programming languages. They are identical to those of Pascal, with the slight difference that keywords cannot be escaped using `&`.

Identifiers may start with an uppercase or lowercase letter from `A` to `Z` (`a` to `z` respectively) or an underline, and may contain the same set of characters plus the addition of digits from `0` to `9`.

Spaces, operators, comments or any other special characters, including language-specific letters like the German _umlauts_ (`Ä`, `Ö`, `Ü`) or _eszett_ (`ß`) are not possible. They are, however, possible inside string literals which pose no restrictions on characters whatsoever.

### Examples
Some valid identifiers in MFL could be: `sample`, `SamPle`, `SAMPLE`, `Sample_0`, `_sam_ple` or `_0_Sample`.

Invalid identifiers are for example: `0_Sample`, `Sam ple`, `Sam-ple`, `Sämple`, `?(Sample)`* or `Sam|ple`.

*) Although `?(Sample)` would be a valid expression and could be evaluated, it is not a possible identifier for itself.