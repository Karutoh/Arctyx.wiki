# Operators and Expressions

## Operators

| Operator | Meaning |
| --- | --- |
| `=` | assignment |
| `+=` `-=` `*=` `/=` `%=` `&=` `\|=` `^=` `<<=` `>>=` | compound assignment |
| `+` `-` `*` `/` `%` | arithmetic |
| `++` `--` | increment and decrement, prefix or postfix |
| `<` `>` `<=` `>=` `==` `!=` | comparison |
| `&&` `\|\|` | logical and, logical or |
| `!` | logical not |
| `&` `\|` `^` | bitwise and, or, xor |
| `~` | bitwise not |
| `<<` `>>` | shifts |
| `cond ? a : b` | ternary |
| `&` | address-of, in unary position |
| `*` | multiply, or dereference in unary position |
| `.` `->` | class and struct member access |
| `::` | namespace, enum, static-method, and base-method qualification |
| `[]` | indexing |
| `(T)` `(T *)` `(Const T *)` | cast |
| `Sizeof` | allocation size in bytes |

Logical conditions treat zero as false and any other value as true. `!x` is `True` when `x` is zero, `False`, or `Null`. `~x` inverts the bits of an integer. `cond ? a : b` selects `a` when `cond` is nonzero and `b` otherwise.

## Precedence

From lowest to highest binding among binary operators:

1. `?:`
2. `||`
3. `&&`
4. `|`
5. `^`
6. `&`
7. `==` `!=`
8. `<` `>` `<=` `>=`
9. `<<` `>>`
10. `+` `-`
11. `*` `/` `%`

Unary `!`, `~`, `-`, `&`, and `*` bind tighter than binary operators. Parentheses group subexpressions. The splitter prefers the lowest-precedence operator, scanning from the left and keeping the rightmost operator of that precedence.

## Assignment

```text
n = n + 1
n += 3
++n
n++
```

`Const` bindings reject assignment and increment. `Const T *` rejects stores through the pointer. `T * Const` rejects reassignment of the pointer. See [Visibility, Static, and Const](Visibility-Static-and-Const).

## Integer and float arithmetic

Integer operators use the width of the operands after conversion. Signed overflow wraps. Division and remainder use the CPU instruction for the operand types.

Float operators use `Float_32` or `Float_64` arithmetic. Mixing an integer with a float converts the integer to float.

## Comparisons

Comparisons produce a truth value used by `If`, `While`, `For`, `Switch`, and boolean assignment. String literals compare as addresses. Content comparison belongs in library code.

## Logical operators

`&&` and `||` combine conditions. A condition is false when the evaluated value is zero. `!` inverts a condition.

## Calls in expressions

```text
UInt_64 n = Add(90, 20) + Add(1, 1)
Return Four() * 12 + 24
UInt_64 lineNo = ScrollBase() + lineInView + 1
Outer o = MakeOuter()
UInt_64 v = MakeOuter().inner.value
```

Nested calls and arithmetic after a call are part of the same expression. A member chain such as `Make().value` reads a field of a temporary class value.

## Member chains and indexing

```text
o.inner.value = 8
items[i].value = 11
heap[0].value = 7
holder.items[0].value = 4
```

`items[i].field` reads or writes a field of an indexed class element. Member chains such as `o.inner.value` and `items[i].inner.field` read or write nested fields.

A class may overload `[]`. A load such as `bag[i]` calls that operator. Assignment `bag[i] = v` stores through the pointer or reference the operator returns.

## Multi-value expressions

A function that returns several values is used as a call on the right of a multi-value assignment. See [Functions](Functions).

A single destination may take the first return value:

```text
UInt_64 first = Pair(11, 12)
```

## Class operators

When the left operand is a class object, `+`, `==`, `=`, `[]`, and the other overloadable operators call the class method of that name. See [Move, Copy, and Operator Overloads](Move-Copy-and-Operators).

A C-style cast such as `(UInt_64)obj` or `(Const Char_8 *)obj` uses the class conversion operator when the operand is a class object or `this`.

Pointer arithmetic on a class pointer moves the pointer. To invoke a class operator on a pointer object, dereference it first: `*p + b`.
