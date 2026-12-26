# Memory and Heap

## Heap unit contract

Executables and shared libraries load a heap unit. `--library` skips it.

The unit defines:

```text
UInt_64 OperatorNew(UInt_64 size)
Void OperatorDelete(UInt_64 ptr)
Void OperatorDeleteArray(UInt_64 ptr)
```

The compiler looks up `ehs::Heap::OperatorNew`, `ehs::Heap::OperatorDelete`, and `ehs::Heap::OperatorDeleteArray` first, then the unqualified names. The shipped heap units declare those functions inside `Namespace ehs` and `Namespace Heap`. Windows allocates with `VirtualAlloc`. Linux allocates with `mmap` through `Syscall`. The shipped macOS units call `mmap` through `Extern`. Fresh anonymous mappings and `MEM_COMMIT` allocations start as zeros. Stack class locals are zeroed by the compiler before construction. See [Classes](Classes).

`--heap` selects the unit. Filename tags apply. A relative path resolves from the source file. If omitted, the compiler loads `Heap` next to `ArctyxTools`, or from the parent folder when the tool sits in `build`.

Shipped units: `Heap_Windows.arc`, `Heap_X64_Linux.arc`, `Heap_AARCH64_Linux.arc`, `Heap_X64_MacOS.arc`, `Heap_AARCH64_MacOS.arc`.

Windows uses `VirtualAlloc` and `VirtualFree`. Linux uses `mmap` and `munmap` through `Syscall`. The shipped macOS units call `mmap` through `Extern` and currently leave delete as a no-op.

## Allocation

See [Built-in Functions](Built-in-Functions) for every `New` form.

The compiler rounds the requested size up to a multiple of 16. Size 0 becomes 1 first. Heap arrays include an 8-byte count cookie in front of the first element. The returned pointer names the first element. `name.Length` reads that cookie.

A class heap array default-constructs each element. A primitive heap declaration may use a brace initializer.

## Release

See [Built-in Functions](Built-in-Functions) for `Del` and `DelArr`.

`Del` of a class pointer runs the vtable destructor, then `OperatorDelete`. `DelArr` of a primitive array subtracts the cookie and then calls `OperatorDeleteArray`. `DelArr` of a class array destroys elements last to first, then `OperatorDeleteArray` with the original allocation address. `DelArr` of `Null` is a no-op.

Neither keyword clears the pointer.

```text
Defer Del box
Defer DelArr items
```

## Defer

`Defer` records one statement and runs it when the current scope ends. `Defer Del box` and `Defer DelArr items` release heap storage on every path that leaves the scope after that line.

```text
Defer Mark(1)
Defer Del box
Defer DelArr items
```

### When it runs

A `Defer` statement is recorded when execution reaches that line. When the scope ends, recorded statements run in reverse order, then class locals of that scope are destroyed.

This happens on:

- ordinary scope exit
- `Return`
- `Break`
- `Continue`

The function body is a defer scope. `If`, `Elif`, `Else`, `While`, `For`, and `Switch` bodies are defer scopes as well, whether the body is braced or a single statement.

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

`Return` runs every remaining `Defer` in the function, including `Defer` statements from enclosing scopes. `Break` and `Continue` run `Defer` statements recorded in the current loop or `Switch`, including nested bodies inside that loop or `Switch`.

A `Defer` written after a `Continue` in the same loop body runs only on iterations that reach that line.

```text
While (i < 3)
{
	i = i + 1
	If (i == 2)
		Continue
	Defer Mark(6)
}
```

On the iteration where `i` is `2`, `Continue` runs before `Defer Mark(6)`, so that iteration records nothing. The other iterations record `Mark(6)` and run it at the end of the loop body.

### Reverse order

```text
Defer Mark(1)
Defer Mark(2)
Defer Mark(3)
```

When the scope ends, the calls run as `Mark(3)`, then `Mark(2)`, then `Mark(1)`. After those calls, class locals of the scope are destroyed in reverse construction order.

### Nested scopes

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

The marks run as `3`, then `2` at the end of the `If` block, then `4`, then `1` at the end of the function.

### Heap cleanup

```text
Box *box = New Box(4)
Defer Del box
If (box == Null)
	Return 1
Return 0
```

`Defer Del box` releases the heap object on every path that leaves the function after the `Defer` line, including the early `Return`. `Del` runs the class destructor through the vtable.

### Allowed statements

`Defer` takes one following statement on the same line, such as a call, an assignment, `Del`, or `DelArr`.

### Rejected forms

| Form | Message |
| --- | --- |
| `Defer` at file scope | `Defer is only valid inside a function.` |
| `Defer` with no statement | `Defer needs a statement.` |
| `Defer` inside another `Defer` | `Defer cannot nest inside another Defer.` |
| `Defer` of `If`, `Elif`, `Else`, `While`, `For`, `Switch`, `Case`, `Default`, `Return`, `Break`, `Continue`, or `Defer` | `Defer cannot take that statement.` |

See [Control Flow](Control-Flow), [Classes](Classes), and [Diagnostics](Diagnostics).

## Stack

Locals, parameters, and local arrays live on the stack. Class locals are destroyed at scope end. Stack class arrays default-construct each element. `items[i].field` accesses an element field. `items.Length` is the element count.

## Globals

Globals live in `.data` for the life of the program. Class globals are constructed before `Main`.

## Failure

The heap unit reports allocation failure with its own return value, typically 0. The language does not prescribe the allocator algorithm.
