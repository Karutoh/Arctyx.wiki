# Lexical Structure

## Statements

A statement ends at a newline or at `;`. Blank lines are ignored. Consecutive end-of-line markers collapse.

Inside `(` and `[`, `;` is a separator. `For` uses that rule for its three clauses:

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

An identifier that matches a keyword, primitive, `True`, `False`, `Null`, or `this` only by letter case is rejected. `Return` is a keyword; `return` is not a usable identifier.

Primitive type names are case-sensitive: `UInt_64` is a type, `uint_64` is not.

Keywords are case-sensitive: `Return` is a keyword, `return` and `RETURN` are identifiers.

`True` and `False` are boolean literals. Their spelling is case-sensitive.

`Null` is the null pointer literal. The spelling is case-sensitive.

`this` is the instance pointer inside a method, constructor, or destructor. The spelling is case-sensitive.

`Alias` is a declaration keyword only when it is the first token of a line. Elsewhere, `Alias` is an identifier.

## Keywords

`If`, `Elif`, `Else`, `While`, `For`, `Switch`, `Case`, `Default`, `Return`, `Break`, `Continue`, `Defer`, `Const`, `Class`, `Interface`, `Struct`, `Prot`, `Priv`, `Static`, `Virt`, `New`, `Del`, `DelArr`, `Enum`, `Namespace`, `Syscall`, `Extern`, `IsA`, `TypeOf`, `Sizeof`, `FnAddr`, `DataAddr`, `Mv`, `Alias`.

`Pub` is rejected. Declarations are public unless marked `Priv` or `Prot`.

## Numbers

Integer literals may be decimal, hexadecimal, or binary:

```text
0
42
0x10
0b1010
```

Floating-point literals contain a decimal point:

```text
1.5
4.0
```

A leading `-` is a unary operator, so `-1.5` is negation of `1.5`.

## Characters

A character literal is one character in single quotes:

```text
'A'
'\n'
'\t'
'\r'
'\0'
'\\'
'\''
```

A character literal is an integer value in expressions. A character literal longer than one character is an error.

## Strings

A string literal is written in double quotes:

```text
"hello"
""
"{ ok }"
```

Recognized escapes:

| Escape | Value |
| --- | --- |
| `\n` | newline |
| `\t` | tab |
| `\r` | carriage return |
| `\0` | NUL |
| `\\` | backslash |
| `\"` | quote |
| `\'` | apostrophe |
| `\{` `\}` | brace |

Any other escaped character is kept as that character.

A string literal such as `"hi"` has type `Char_8 *`. String literals used as values are stored in `.data`. A `Char_8` array initialized from a string copies those bytes, including a trailing NUL when the initializer is a string.

## Scope punctuation

`::` qualifies namespace, enum, nested namespace, static-method, and base-method names:

```text
ehs::Console::Write
Color::Green
Box::Count
Animal::Eat
```

`.` and `->` access class and struct members. An indexed class element uses `.` for fields, as in `items[i].value`.

## Directives

```text
#include "unit.arc"
```

See [Includes and Libraries](Includes-and-Libraries).
