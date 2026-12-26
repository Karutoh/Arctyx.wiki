# Lexical Structure

## Statements and blocks

A statement ends at a newline or at `;`. Blank lines are ignored.

Inside `(` and `[`, `;` separates `For` clauses:

```text
For (UInt_64 i = 0; i < 10; ++i)
{
	sum = sum + i
}
```

Function, method, class, interface, struct, enum, and namespace bodies are braced blocks. The usual form puts `{` on the line after the header.

## Comments

```text
// line comment

/* block comment */
```

## Identifiers

An identifier starts with a letter or `_` and continues with letters, digits, or `_`.

These spellings are reserved and case-sensitive:

- Every keyword on [Keyword Reference](Keyword-Reference)
- Every primitive on [Types](Types)
- `True`, `False`, `Null`, `this`

A name that matches one of those spellings only by letter case is rejected:

```text
'return' is not valid; the keyword is 'Return'.
'uint_64' is not valid; the primitive is 'UInt_64'.
'true' is not valid; use 'True'.
```

`Alias` is a keyword only as the first token of a line.

`Pub` is not a keyword. Writing `Pub` reports `Pub is not a keyword. Declarations are public unless marked Priv or Prot.`

## Numbers

| Form | Example |
| --- | --- |
| Decimal integer | `42` |
| Hexadecimal integer | `0x10`, `0X10` |
| Binary integer | `0b1010`, `0B1010` |
| Float | `1.5`, `4.0` |

`0x10` is `16`. `0b1010` is `10`. A leading `-` is unary negation, so `-1.5` is negation of `1.5`.

## Characters

```text
'A'
'\n'
'\t'
'\r'
'\0'
'\\'
'\''
```

A character literal is an integer value. `'A'` is `65`. A literal longer than one character reports `Characters cannot extend to more than one.` An unterminated literal reports `Unterminated character literal.`

## Strings

```text
"hello"
""
"{ ok }"
```

A string literal has type `Char_8 *`. Escapes: `\n`, `\t`, `\r`, `\0`, `\\`, `\"`, `\'`, `\{`, `\}`. Any other escaped character is kept as that character.

String literals used as values are stored in `.data`. A `Char_8` array initialized from a string copies those bytes, including a trailing NUL.

`==` on two `Char_8 *` values compares addresses.

## Punctuation

| Token | Use |
| --- | --- |
| `::` | Namespace, enum, static method, base method |
| `&` | Address-of, bitwise and, and the reference type `T &` |
| `.` | Member of an object or indexed class element |
| `->` | Member of a pointer |
| `[]` | Indexing |
| `()` | Calls, conditions, grouping |
| `{}` | Blocks and initializers |
| `,` | Lists |
| `:` | Inheritance, `Case`, range-for, ternary |

## Directive

```text
#include "unit.arc"
```

See [Includes and Libraries](Includes-and-Libraries).
