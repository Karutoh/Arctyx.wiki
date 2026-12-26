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

The condition is written in parentheses. The body may be a braced block or a single following statement:

```text
If (n == 0)
	Return 1
```

`Elif` and `Else` attach to the preceding `If` or `Elif`. Nested `If` statements are allowed.

## While

```text
UInt_64 i = 0
While (i < 3)
{
	++i
}
```

The body may also be a single statement.

## For

```text
UInt_64 sum = 0
For (UInt_64 i = 0; i < 10; ++i)
{
	If (i == 3)
		Continue
	If (i == 8)
		Break
	sum = sum + i
}
```

A `For` header has three clauses separated by `;` inside the parentheses:

1. initializer
2. condition
3. step

Any clause may be empty in the usual C-style pattern, as long as the two `;` separators remain.

Range-for walks a stack array or a heap array created with `New`:

```text
For (UInt_64 n : nums)
{
	sum = sum + n
}

For (Inner it : items)
	itemSum = itemSum + it.value
```

The form is `For (Type name : array)`. The element name is a copy of each primitive element, or a pointer-like binding for a class element so `it.value` reads that element.

## Switch, Case, Default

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

`Switch` selects the first matching `Case`. `Default` runs when no `Case` matches. A `Case` falls through to the next arm unless `Break` leaves the `Switch`.

`Break` inside a `Switch` leaves that `Switch`. `Continue` still targets the enclosing loop.

Statements inside a `Switch` must follow a `Case` or `Default`. `Default` takes no value. A `Switch` may have at most one `Default`.

## Break and Continue

`Break` leaves the nearest `While`, `For`, or `Switch`. `Continue` skips to the next loop iteration. `Continue` in a `For` loop runs the step clause before the next condition check.

`Break` outside a loop or `Switch` is an error. `Continue` outside a loop is an error.

## Defer

```text
Box *box = New Box(4)
Defer Del box
```

`Defer` records one statement and runs it when the current scope ends, including an early `Return`, `Break`, or `Continue`. Several `Defer` statements in the same scope run in reverse order, then stack class objects of that scope are destroyed.

A `Defer` written after a condition that never returns still runs when its scope ends. A `Defer` inside an inner block runs when that block ends, before later statements of the outer block.

`Defer` is valid only inside a function. `Defer` cannot nest inside another `Defer`. The deferred statement cannot be `If`, `While`, `For`, `Switch`, `Return`, or another `Defer`.

## Return

```text
Return
Return 0
Return a, b
```

`Return` with no value is for `Void` functions. `Return` with one value is the ordinary function result. `Return` with several values matches a multi-return signature.

A function that returns several values must return that same count. A function with one return type rejects a multi-value `Return`.

`Return` runs the current scope's `Defer` statements, then destroys remaining class locals.
