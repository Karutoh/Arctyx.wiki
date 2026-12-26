# Memory and heap

Stack locals die with their scope. Heap storage lives until the program releases it. `Defer` is the construct that runs cleanup on every path that leaves a scope. This chapter covers both.

## The heap unit

Executables and shared libraries load a heap unit. `--library` skips it. The unit defines:

```text
UInt_64 OperatorNew(UInt_64 size)
Void OperatorDelete(UInt_64 ptr)
Void OperatorDeleteArray(UInt_64 ptr)
```

The compiler looks up `ehs::Heap::OperatorNew`, `ehs::Heap::OperatorDelete`, and `ehs::Heap::OperatorDeleteArray` first, then the unqualified names. The shipped units declare those functions inside `Namespace ehs` and `Namespace Heap`.

`--heap` selects the unit. Filename tags apply. If `--heap` is omitted, the compiler loads `Heap` next to `ArctyxTools`, or from the parent folder when the tool sits in `build`.

Shipped units: `Heap_Windows.arc`, `Heap_X64_Linux.arc`, `Heap_AARCH64_Linux.arc`, `Heap_X64_MacOS.arc`, `Heap_AARCH64_MacOS.arc`.

Windows allocates with `VirtualAlloc` and frees with `VirtualFree`. Linux allocates with `mmap` through `Syscall` and frees with `munmap`. The shipped macOS units call `mmap` through `Extern` and currently leave delete as a no-op.

If `OperatorNew` is missing, the compiler reports `Heap OperatorNew not found.`

## Allocate

```text
UInt_64 *n = New UInt_64
UInt_64 *v = New UInt_64(4)
Box *box = New Box()
Box *ready = New Box(4)
UInt_8 *buf = New UInt_8[4]
UInt_8 *filled = New UInt_8[] = {1, 2, 3}
Item *items = New Item[3]
```

The compiler rounds the requested size up to a multiple of 16. Size 0 becomes 1 first. Heap arrays include an 8-byte count cookie in front of the first element. The returned pointer names the first element. `name.Length` reads that cookie.

In a declaration such as `UInt_64 *v = New UInt_64(4)`, a primitive `New` stores that initializer. A full-expression `New UInt_64(...)` allocates the primitive without that store. `New Class(...)` constructs the heap object.

Heap array brace initializers are a declaration form and require a primitive element type. A class heap array default-constructs each element. Abstract classes and interfaces cannot be allocated.

## Release

```text
Del ptr
Del this->ptr
DelArr buf
DelArr this->items
```

`Del` of a class pointer runs the vtable destructor, then `OperatorDelete`. `Del` of a primitive pointer calls `OperatorDelete`. `DelArr` of a primitive array subtracts the cookie and calls `OperatorDeleteArray`. `DelArr` of a class array destroys elements last to first, then frees the original allocation. `DelArr` of `Null` is a no-op. Neither keyword clears the pointer.

## Defer

`Defer` records one statement and runs it when the current scope ends. `tests/defer.arc` is the walkthrough.

```text
Defer Mark(1)
Defer Del box
Defer DelArr items
```

A `Defer` is recorded when execution reaches that line. When the scope ends, recorded statements run in reverse order, then class locals of that scope are destroyed. This happens on ordinary scope exit, `Return`, `Break`, and `Continue`.

The function body is a defer scope. `If`, `Elif`, `Else`, `While`, `For`, and `Switch` bodies are defer scopes as well, whether the body is braced or a single statement.

### Return and a skipped line

```text
UInt_8 Early(Bool fail)
{
	Defer Mark(1)
	If (fail)
		Return 7
	Mark(2)
	Return 0
}
```

`Early(True)` runs `Mark(1)` before returning `7`. `Early(False)` runs `Mark(2)`, then `Mark(1)`.

```text
If (False)
	Return 1
Defer Mark(3)
```

The `Defer` after a skipped `If` still runs, because execution reaches that line.

`Return` runs every remaining `Defer` in the function, including `Defer` statements from enclosing scopes. `Break` and `Continue` run `Defer` statements recorded in the current loop or `Switch`, including nested bodies inside that loop or `Switch`.

### Reverse order and nested scopes

```text
Defer Mark(1)
Defer Mark(2)
Defer Mark(3)
```

When the scope ends, the calls run as `Mark(3)`, then `Mark(2)`, then `Mark(1)`.

```text
UInt_8 Nested()
{
	Defer Mark(1)
	If (True)
	{
		Defer Mark(2)
		Mark(3)
	}
	Mark(4)
	Return 0
}
```

The marks run as `3`, then `2` at the end of the `If` block, then `4`, then `1` at the end of the function. The test encodes that order as `3241`.

### Loops

```text
While (i < 3)
{
	i = i + 1
	If (i == 2)
		Continue
	Defer Mark(6)
}
```

On the iteration where `i` is `2`, `Continue` runs before `Defer Mark(6)`, so that iteration records nothing. The other two iterations record `Mark(6)`, and the test expects `hits == 2`.

`LoopBreak` records `Mark(5)` on the first two iterations and then `Break`s, so `hits` is `2`.

### Heap cleanup

```text
Box *box = New Box(4)
Defer Del box
If (box == Null)
	Return 1
Return 0
```

`Defer Del box` releases the heap object on every path that leaves the function after the `Defer` line. `Del` runs the class destructor through the vtable. The test expects the destructor to run once.

### Allowed and rejected forms

`Defer` takes one following statement on the same line, such as a call, an assignment, `Del`, or `DelArr`.

- `Defer` at file scope: `Defer is only valid inside a function.`
- `Defer` with no statement: `Defer needs a statement.`
- `Defer` inside another `Defer`: `Defer cannot nest inside another Defer.`
- `Defer` of `If`, `Elif`, `Else`, `While`, `For`, `Switch`, `Case`, `Default`, `Return`, `Break`, `Continue`, or `Defer`: `Defer cannot take that statement.`

## Stack and globals

Locals, parameters, and local arrays live on the stack. Class locals are destroyed at scope end. Stack class arrays default-construct each element. Globals live in `.data`. Class globals are constructed before `Main`.

## Allocation failure

The heap unit reports allocation failure with its own return value, typically 0. The language does not prescribe the allocator algorithm.
