# Keyword Reference

Every keyword is case-sensitive. `Return` is a keyword. `return` and `RETURN` are rejected as identifiers because they match a keyword only by letter case.

`Pub` is not a keyword. Writing `Pub` is an error.

The complete keyword list is:

`If`, `Elif`, `Else`, `While`, `For`, `Switch`, `Case`, `Default`, `Return`, `Break`, `Continue`, `Defer`, `Const`, `Class`, `Interface`, `Struct`, `Prot`, `Priv`, `Static`, `Virt`, `New`, `Del`, `DelArr`, `Enum`, `Namespace`, `Syscall`, `Extern`, `IsA`, `TypeOf`, `FnAddr`, `DataAddr`, `Mv`, `Alias`, `Sizeof`.

`Length` is not a keyword. It is written as `name.Length`.

## Control flow

### `If`, `Elif`, `Else`

```text
If (condition)
	statement
Elif (condition)
{
	statements
}
Else
	statement
```

The condition is parenthesized. The body is one statement or a braced block.

### `While`

```text
While (condition)
{
	statements
}
```

### `For`

```text
For (UInt_64 i = 0; i < n; ++i)
	statement

For (Type name : array)
	statement
```

The three-clause form uses `;` inside the parentheses. The range form walks a stack array or a heap array created with `New`.

### `Switch`, `Case`, `Default`

```text
Switch (value)
{
	Case 1:
		statement
		Break
	Case Color::Green:
		statement
	Default:
		statement
}
```

`Case` takes a constant integer, character, or enum value. Arms fall through unless `Break` leaves the `Switch`. See [Control Flow](Control-Flow).

### `Break`, `Continue`

`Break` leaves the nearest loop or `Switch`. `Continue` skips to the next loop iteration.

### `Defer`

```text
Defer Del box
Defer Mark(1)
```

Runs one statement when the current scope ends. Several `Defer` statements in one scope run in reverse order, then class locals are destroyed. See [Memory and Heap](Memory-and-Heap#defer).

### `Return`

```text
Return
Return value
Return a, b
```

## Declarations

### `Class`

```text
Class Box
{
	UInt_64 value
	Box()
	{
	}
}
```

See [Classes](Classes).

### `Interface`

```text
Interface Named
{
	Virt UInt_64 Id() = Null
}
```

See [Inheritance and Interfaces](Inheritance-and-Interfaces).

### `Struct`

```text
Struct Point
{
	UInt_64 x
	UInt_64 y
}
```

See [Structs](Structs).

### `Enum`

```text
Enum Color
{
	Red
	Green = 5
}
```

See [Namespaces and Enums](Namespaces-and-Enums).

### `Namespace`

```text
Namespace Math
{
	UInt_64 Add(UInt_64 a, UInt_64 b)
	{
		Return a + b
	}
}
```

### `Alias`

```text
Alias Box64 = Box<UInt_64>
```

`Alias` is a keyword only as the first token of a line. See [Templates and Aliases](Templates-and-Aliases).

### `Extern`

```text
Extern "kernel32.dll" UInt_64 GetStdHandle(UInt_32 nStdHandle)
```

See [Foreign Functions](Foreign-Functions).

## Modifiers

| Keyword | Meaning |
| --- | --- |
| `Priv` | Visible only in the owning class, struct, or compilation |
| `Prot` | Visible in the class and derived classes |
| `Static` | Shared class member, persistent local, or hidden file-scope symbol |
| `Const` | Immutable binding, `Const T *` pointee, `T * Const` binding, or `Const` method |
| `Virt` | Virtual instance method, operator, or conversion |
| `Mv` | Move source; the parameter must be a reference. See [References](References) |

See [Visibility, Static, and Const](Visibility-Static-and-Const) and [Move, Copy, and Operator Overloads](Move-Copy-and-Operators).

## Built-in keywords

`New`, `Del`, `DelArr`, `Sizeof`, `IsA`, `TypeOf`, `FnAddr`, `DataAddr`, `Syscall`, and `Mv` are documented on [Built-in Functions](Built-in-Functions).
