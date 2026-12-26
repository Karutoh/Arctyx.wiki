# Control Flow

## `If`, `Elif`, `Else`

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

If (n == 0)
	Return 1
```

The condition is parenthesized. The body may be a block or one following statement. `Elif` and `Else` attach to the preceding `If` or `Elif`.

## `While`

```text
While (i < 3)
{
	++i
}
```

## `For`

Three-clause form:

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

Any clause may be empty if both `;` separators remain. `Continue` runs the step clause before the next condition check.

Range form:

```text
For (UInt_64 n : nums)
	sum = sum + n

For (Inner it : items)
	itemSum = itemSum + it.value
```

The source must be a stack array or a heap array created with `New`. A primitive element is copied. A class element is a pointer-like binding.

## `Switch`, `Case`, `Default`

```text
Switch (kind)
{
	Case 1:
		Return 10
	Case 'A':
		Return 1
	Case Color::Green:
		hits = hits + 1
		Break
	Default:
		Return 0
}
```

Rules:

- The condition is parenthesized
- The body is braced
- `Case` needs a constant integer, character, or enum value
- Duplicate `Case` values are rejected
- `Default` takes no value
- At most one `Default`
- Statements must follow a `Case` or `Default`
- Arms fall through unless `Break` leaves the `Switch`
- `Break` inside a `Switch` leaves that `Switch`
- `Continue` still targets the enclosing loop

## `Break` and `Continue`

`Break` leaves the nearest `While`, `For`, or `Switch`. `Continue` skips to the next loop iteration. `Continue` outside a loop is an error. `Break` outside a loop or `Switch` is an error.

## `Defer`

```text
Defer Mark(1)
Defer Del box
```

`Defer` records one statement. When the scope ends, deferred statements run in reverse order, then class locals of that scope are destroyed. This happens on ordinary scope exit and on `Return`, `Break`, and `Continue`.

A nested block runs its own `Defer` statements when that block ends.

Rejected forms:

- `Defer` outside a function
- `Defer` inside another `Defer`
- `Defer` of `If`, `While`, `For`, `Switch`, `Return`, `Break`, `Continue`, or `Defer`

## `Return`

```text
Return
Return 0
Return a, b
```

`Return` runs deferred statements, destroys remaining class locals, and leaves the function. The return count must match the function signature.

## Blocks

```text
If (True)
{
	Box local(1)
	Defer Mark(2)
}
```

A braced block is a scope. Class locals constructed in that block are destroyed when the block ends.
