# Lexical Structure

## Statements

A statement ends at a newline or at `;`. Blank lines are ignored. Consecutive end-of-line markers collapse.

Inside `(` and `[`, `;` is a separator. `For` uses that rule:

```text
For (UInt_64 i = 0; i < 10; ++i)
{
	sum = sum + i
}
```

## Comments

```text
// line comment

/* block
   comment */
```

Braces and quotes inside comments are ignored by the parser.

## Identifiers

An identifier starts with a letter or `_` and continues with letters, digits, or `_`.

Keywords, primitive names, `True`, `False`, `Null`, and `this` are case-sensitive. An identifier that matches one of those names only by letter case is rejected:

```text
'return' is not valid; the keyword is 'Return'.
'uint_64' is not valid; the primitive is 'UInt_64'.
'true' is not valid; use 'True'.
```

`Alias` is a declaration keyword only when it is the first token of a line. Elsewhere, `Alias` is an identifier.

## Keywords

`If`, `Elif`, `Else`, `While`, `For`, `Switch`, `Case`, `Default`, `Return`, `Break`, `Continue`, `Defer`, `Const`, `Class`, `Interface`, `Struct`, `Prot`, `Priv`, `Static`, `Virt`, `New`, `Del`, `DelArr`, `Enum`, `Namespace`, `Syscall`, `Extern`, `IsA`, `TypeOf`, `Sizeof`, `FnAddr`, `DataAddr`, `Mv`, `Alias`.

`Pub` is rejected. Declarations are public unless marked `Priv` or `Prot`.

## Literals

Integer literals may be decimal, hexadecimal, or binary: `42`, `0x10`, `0b1010`.

Floating-point literals contain a decimal point: `1.5`, `4.0`. A leading `-` is unary negation.

A character literal is one character in single quotes: `'A'`, `'\n'`, `'\0'`. In expressions it is an integer value. A literal longer than one character is an error.

A string literal is written in double quotes. It has type `Char_8 *`. Recognized escapes are `\n`, `\t`, `\r`, `\0`, `\\`, `\"`, `\'`, `\{`, and `\}`. Any other escaped character is kept as that character.

`True` and `False` are boolean literals. `Null` is the null pointer literal. `this` is the instance pointer inside a method, constructor, or destructor.

## Punctuation

`::` qualifies namespace, enum, nested namespace, static-method, and base-method names.

`.` and `->` access class and struct members. An indexed class element uses `.` for fields, as in `items[i].value`.

## Directives

```text
#include "unit.arc"
```

See [Includes and Libraries](Includes-and-Libraries).
