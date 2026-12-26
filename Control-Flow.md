# Control Flow

Keywords are case-sensitive.

## If, Elif, Else

```text
If (n == 1)
{
	Return 1
}
Elif (n == 2)
{
	Return 2
}
Else
{
	Return 0
}
```

The condition is written in parentheses. The body may be a braced block or a single following statement. `Elif` and `Else` attach to the preceding `If` or `Elif`.

## While

```text
UInt_64 i = 0
While (i < 3)
{
	++i
}
```

## For

```text
For (UInt_64 i = 0; i < 10; ++i)
{
	If (i == 3)
		Continue
	If (i == 8)
		Break
	sum = sum + i
}
```

A `For` header has initializer, condition, and step, separated by `;`. Any clause may be empty if the two separators remain.

Range-for walks a stack array or a heap array created with `New`:

```text
For (UInt_64 n : nums)
	sum = sum + n

For (Inner it : items)
	itemSum = itemSum + it.value
```

The form is `For (Type name : array)`. A primitive element is a copy. A class element is a pointer-like binding, so `it.value` reads that element.

## Switch

```text
Switch (kind)
{
	Case Color::Red:
		Return 1
	Case 2:
		hits = hits + 1
		Break
	Default:
		Return 0
}
```

`Switch` needs a condition in parentheses and a braced body. A `Case` value is a constant integer, character, or enum value. Duplicate `Case` values are rejected.

A matching `Case` runs. `Default` runs when no `Case` matches. A `Case` falls through unless `Break` leaves the `Switch`. `Break` inside a `Switch` leaves that `Switch`. `Continue` still targets the enclosing loop.

Statements inside a `Switch` must follow a `Case` or `Default`. `Default` takes no value. A `Switch` may have at most one `Default`.

## Break and Continue

`Break` leaves the nearest `While`, `For`, or `Switch`. `Continue` skips to the next loop iteration. In a `For` loop, `Continue` runs the step clause before the next condition check.

## Defer

```text
Box *box = New Box(4)
Defer Del box
```

`Defer` records one statement and runs it when the current scope ends, including an early `Return`, `Break`, or `Continue`. Several `Defer` statements in the same scope run in reverse order. Stack class objects of that scope are destroyed after those deferred statements.

`Defer` is valid only inside a function. It cannot nest inside another `Defer`. The deferred statement cannot be `If`, `While`, `For`, `Switch`, `Return`, `Break`, `Continue`, or another `Defer`.

## Return

```text
Return
Return 0
Return a, b
```

`Return` with no value is for `Void` functions. One value is the ordinary result. Several values match a multi-return signature. `Return` runs the current scope's `Defer` statements, then destroys remaining class locals.
