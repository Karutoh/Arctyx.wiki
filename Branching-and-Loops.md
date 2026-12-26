# Branching and loops

Control flow chooses a path or repeats a body. Every `If`, `Elif`, `Else`, `While`, `For`, and `Switch` body is a `Defer` scope. `Defer` itself is documented on [Memory and heap](Memory-and-Heap#defer).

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
	Return 0
```

The condition is parenthesized. Zero is false. The body may be a block or one following statement. `Elif` and `Else` attach to the preceding `If` or `Elif`.

## `While`

```text
While (i < 3)
{
	++i
}
```

## `For`

```text
For (UInt_64 i = 0; i < 10; ++i)
{
	If (i == 3)
		Continue
	If (i == 8)
		Break
	sum = sum + i
}

For (UInt_64 n : nums)
	sum = sum + n

For (Inner it : items)
	itemSum = itemSum + it.value
```

Any three-clause slot may be empty if both `;` separators remain. `Continue` runs the step clause before the next condition check. Range-for needs a stack array or a heap array created with `New`.

## `Switch`

`tests/switch.arc` covers constants, characters, enums, fallthrough, and a `Switch` inside a loop:

```text
Switch (n)
{
	Case 1:
		hits = hits + 1
	Case 2:
		hits = hits + 10
		Break
	Default:
		hits = 7
}
```

`Fall(1)` is `11` because `Case 1` falls into `Case 2`. `Fall(2)` is `10`. `Fall(8)` is `7`.

The condition is parenthesized and the body is braced. `Case` needs a constant integer, character, or enum value. Duplicate values report `Duplicate Case value.` `Default` takes no value, and a second `Default` reports `Switch already has a Default.` Statements have to follow a `Case` or `Default`. `Break` inside a `Switch` leaves that `Switch`. `Continue` still targets the enclosing loop. In `LoopSwitch`, `Switch` `Break` on `i == 2` leaves the `Switch`, then `Continue` skips the `hits = hits + 10` line, and the function returns `22`.

## `Break`, `Continue`, `Return`

`Break` leaves the nearest `While`, `For`, or `Switch`. `Continue` skips to the next loop iteration. `Continue` outside a loop reports `Continue outside of loop.` `Break` outside a loop or `Switch` reports `Break outside of loop or Switch.`

`Return` leaves the function. `Return a, b` is valid only in a multi-return function. `Return` runs remaining function `Defer` statements and destroys remaining class locals.

## Blocks

```text
If (True)
{
	Box local(1)
}
```

A braced block is a scope. Class locals constructed in that block are destroyed when the block ends.
