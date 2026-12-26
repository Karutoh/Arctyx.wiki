# Source form

This chapter is the grammar of a file: how statements end, how names are spelled, and which words the compiler reserves.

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

## Names

An identifier starts with a letter or `_` and continues with letters, digits, or `_`.

These spellings are reserved and case-sensitive:

- `If`, `Elif`, `Else`, `While`, `For`, `Switch`, `Case`, `Default`, `Return`, `Break`, `Continue`, `Defer`
- `Const`, `Class`, `Interface`, `Struct`, `Prot`, `Priv`, `Static`, `Virt`
- `New`, `Del`, `DelArr`, `Enum`, `Namespace`, `Syscall`, `Extern`
- `IsA`, `TypeOf`, `FnAddr`, `DataAddr`, `Mv`, `Alias`, `Sizeof`
- `Bool`, `Byte`, `Char_8`, `Char_16`, `Char_32`, `UInt_8`, `UInt_16`, `UInt_32`, `UInt_64`, `SInt_8`, `SInt_16`, `SInt_32`, `SInt_64`, `Float_32`, `Float_64`, `Void`
- `True`, `False`, `Null`, `this`

A name that matches one of those spellings only by letter case is rejected:

```text
'return' is not valid; the keyword is 'Return'.
'uint_64' is not valid; the primitive is 'UInt_64'.
'true' is not valid; use 'True'.
```

`Alias` is a keyword only as the first token of a line. `Pub` is not a keyword. Writing `Pub` reports `Pub is not a keyword. Declarations are public unless marked Priv or Prot.`

`Length` is written `name.Length`. It is not a keyword.

## Punctuation

| Token | Use |
| --- | --- |
| `::` | namespace, enum, static method, base method |
| `&` | address-of, bitwise and, reference type `T &` |
| `.` | member of an object or indexed class element |
| `->` | member of a pointer |
| `[]` | indexing |
| `()` | calls, conditions, grouping |
| `{}` | blocks and initializers |
| `,` | lists |
| `:` | inheritance, `Case`, range-for, ternary |

## One directive

```text
#include "unit.arc"
```

[Includes and linking](Includes-and-Linking) covers the path rules.
