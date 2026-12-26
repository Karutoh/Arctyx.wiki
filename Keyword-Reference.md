# Keyword Reference

Every keyword is case-sensitive. `Return` is a keyword. `return` and `RETURN` are rejected with `'return' is not valid; the keyword is 'Return'.`

The complete keyword list is:

`If`, `Elif`, `Else`, `While`, `For`, `Switch`, `Case`, `Default`, `Return`, `Break`, `Continue`, `Defer`, `Const`, `Class`, `Interface`, `Struct`, `Prot`, `Priv`, `Static`, `Virt`, `New`, `Del`, `DelArr`, `Enum`, `Namespace`, `Syscall`, `Extern`, `IsA`, `TypeOf`, `FnAddr`, `DataAddr`, `Mv`, `Alias`, `Sizeof`.

`Length` is written as `name.Length`. It is not a keyword. `True`, `False`, `Null`, and `this` are reserved identifiers.

`Pub` is not a keyword. Writing `Pub` reports `Pub is not a keyword. Declarations are public unless marked Priv or Prot.`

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

The condition is parenthesized. Zero is false. Any other value is true. The body is one statement or a braced block. `Elif` and `Else` attach to the preceding `If` or `Elif`. Each `If`, `Elif`, and `Else` body is a defer scope. See [Control Flow](Control-Flow).

### `While`

```text
While (condition)
{
	statements
}
```

The condition is parenthesized. The body is a defer scope. `Break` leaves the loop. `Continue` starts the next iteration.

### `For`

```text
For (UInt_64 i = 0; i < n; ++i)
	statement

For (Type name : array)
	statement
```

The three-clause form uses `;` inside the parentheses. Any clause may be empty if both separators remain. `Continue` runs the step clause before the next condition check.

The range form walks a stack array or a heap array created with `New`. A primitive element is copied. A class element binds the array element so `it.value` reads that element.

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

The `Switch` condition is parenthesized and the body is braced. `Case` takes a constant integer, character, or enum value. Duplicate values are rejected. `Default` takes no value, and a `Switch` may have at most one. Statements must follow a `Case` or `Default`. Arms fall through unless `Break` leaves the `Switch`. `Continue` inside a `Switch` still targets the enclosing loop. See [Control Flow](Control-Flow).

### `Break`, `Continue`

`Break` leaves the nearest `While`, `For`, or `Switch`. `Continue` skips to the next loop iteration. `Continue` outside a loop reports `Continue outside of loop.` `Break` outside a loop or `Switch` reports `Break outside of loop or Switch.`

Both keywords run `Defer` statements recorded in the current loop or `Switch`, then destroy class locals of that scope.

### `Defer`

```text
Defer Del box
Defer Mark(1)
```

Records one statement when execution reaches that line and runs recorded statements in reverse order when the current scope ends. `Return`, `Break`, and `Continue` also run deferred statements. See [Memory and Heap](Memory-and-Heap#defer).

### `Return`

```text
Return
Return value
Return a, b
```

`Return` runs remaining function `Defer` statements, destroys remaining class locals, and leaves the function. The return count must match the function signature.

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

A class object begins with an 8-byte vptr. See [Classes](Classes).

### `Interface`

```text
Interface Named
{
	Virt UInt_64 Id() = Null
}
```

An interface cannot be constructed. A class implements it with a matching method body. See [Inheritance and Interfaces](Inheritance-and-Interfaces).

### `Struct`

```text
Struct Point
{
	UInt_64 x
	UInt_64 y
}
```

A struct groups fields and has no vptr. See [Structs](Structs).

### `Enum`

```text
Enum Color
{
	Red
	Green = 5
}
```

Members are `UInt_64` constants named `Color::Red`. See [Namespaces and Enums](Namespaces-and-Enums).

### `Namespace`

```text
Namespace Math
{
	UInt_64 Add(UInt_64 a, UInt_64 b)
	{
		Return a + b
	}
}

UInt_64 n = Math::Add(2, 3)
```

Outside the namespace, call the full path with `::`. `Main` must be declared outside any namespace.

### `Alias`

```text
Alias Box64 = Box<UInt_64>
```

`Alias` is a keyword only as the first token of a line. It names a class template instantiation declared in the same source as the template. See [Templates and Aliases](Templates-and-Aliases).

### `Extern`

```text
Extern "kernel32.dll" UInt_64 GetStdHandle(UInt_32 nStdHandle)
Extern UInt_64 Helper(UInt_64 n)
```

Declares a C ABI function. See [Foreign Functions](Foreign-Functions).

## Modifiers

| Keyword | Meaning |
| --- | --- |
| `Priv` | Visible only in the owning class, struct, or defining compilation |
| `Prot` | Visible in the class and derived classes |
| `Static` | Shared class member, persistent local, or hidden file-scope symbol |
| `Const` | Immutable binding, `Const T *` pointee, `T * Const` binding, or `Const` method |
| `Virt` | Virtual instance method, operator, or conversion. `= Null` makes it pure |
| `Mv` | Move source. The parameter must be a reference |

```text
Const UInt_64 *frozen = &value
UInt_64 * Const bound = &value
UInt_64 Get() Const
Virt UInt_64 Eat()
Virt UInt_64 Eat() = Null
Buf(Mv Buf &src)
```

`Const T *` freezes the pointee. `T * Const` freezes the pointer binding. A `Mv` parameter written as a pointer is rejected with `Mv parameters are references. Write 'Mv T &name'.`

See [Visibility, Static, and Const](Visibility-Static-and-Const), [References](References), and [Move, Copy, and Operator Overloads](Move-Copy-and-Operators).

## Built-in keywords

### `New`

```text
UInt_64 *n = New UInt_64
UInt_64 *v = New UInt_64(4)
Box *box = New Box(4)
UInt_8 *buf = New UInt_8[4]
Item *items = New Item[3]
```

Allocates heap storage and returns a pointer. See [Built-in Functions](Built-in-Functions).

### `Del`, `DelArr`

```text
Del ptr
DelArr buf
```

`Del` releases one heap object. `DelArr` releases a heap array. Neither keyword clears the pointer.

### `Sizeof`

```text
Sizeof(UInt_64)
Sizeof(name)
Sizeof(nums)
```

Yields the allocation size in bytes.

### `IsA`, `TypeOf`

```text
Bool ok = IsA(animal, Animal)
UInt_64 id = TypeOf(dog)
```

`IsA` tests the runtime class or an inherited class or interface. `TypeOf` returns the runtime type id. Both take a named pointer local.

### `FnAddr`, `DataAddr`

```text
UInt_64 fp = FnAddr(Twice)
UInt_64 addr = DataAddr(counter)
```

`FnAddr` is a function address. `DataAddr` is a global address.

### `Syscall`

```text
UInt_64 raw = Syscall(9, 0, pages, 3, 34, none, 0)
```

Takes a syscall number and up to six further arguments. Accepted for `--target linux` and `--target macos`. Rejected for Windows.

### `Mv`

```text
Buf b(Mv a)
dst = Mv src
```

Marks a move source. See [Move, Copy, and Operator Overloads](Move-Copy-and-Operators).
