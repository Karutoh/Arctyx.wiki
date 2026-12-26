# Defer

`Defer` records one statement and runs it when the current scope ends.

```text
Defer Mark(1)
Defer Del box
Defer DelArr items
```

## When it runs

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

## Reverse order

```text
Defer Mark(1)
Defer Mark(2)
Defer Mark(3)
```

When the scope ends, the calls run as `Mark(3)`, then `Mark(2)`, then `Mark(1)`. After those calls, class locals of the scope are destroyed in reverse construction order.

## Nested scopes

```text
Defer Mark(1)
If (True)
{
	Defer Mark(2)
	Mark(3)
}
Mark(4)
```

The inner block runs `Mark(2)` when that block ends. The function then runs `Mark(1)` after `Mark(4)`.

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

## Heap cleanup

```text
Box *box = New Box(4)
Defer Del box
If (box == Null)
	Return 1
Return 0
```

`Defer Del box` releases the heap object on every path that leaves the function after the `Defer` line, including the early `Return`. `Del` runs the class destructor through the vtable. See [Memory and Heap](Memory-and-Heap).

## Allowed statements

`Defer` takes one following statement on the same line, such as a call, an assignment, `Del`, or `DelArr`.

## Rejected forms

| Form | Message |
| --- | --- |
| `Defer` at file scope | `Defer is only valid inside a function.` |
| `Defer` with no statement | `Defer needs a statement.` |
| `Defer` inside another `Defer` | `Defer cannot nest inside another Defer.` |
| `Defer` of `If`, `Elif`, `Else`, `While`, `For`, `Switch`, `Case`, `Default`, `Return`, `Break`, `Continue`, or `Defer` | `Defer cannot take that statement.` |

See [Control Flow](Control-Flow), [Classes](Classes), and [Diagnostics](Diagnostics).
