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
| `&` | address-of |
| `*` | multiply, or dereference |
| `.` `->` | member access |
| `::` | qualification |
| `[]` | indexing |
| `(T)` `(T *)` `(Const T *)` | cast |
| `Sizeof` | allocation size in bytes |

Logical conditions treat zero as false and any other value as true. `!x` is `True` when `x` is zero, `False`, or `Null`. `~x` inverts the bits of an integer. `cond ? a : b` selects `a` when `cond` is nonzero and `b` otherwise.

## Precedence

The ternary operator is applied before binary operators. Among binary operators, from lowest to highest:

1. `||`
2. `&&`
3. `|`
4. `^`
5. `&`
6. `==` `!=`
7. `<` `>` `<=` `>=`
8. `<<` `>>`
9. `+` `-`
10. `*` `/` `%`

Unary `!`, `~`, `-`, `&`, and `*` bind tighter than binary operators. Parentheses group subexpressions.

## Assignment and arithmetic

```text
n = n + 1
n += 3
++n
n++
```

`Const` bindings reject assignment and increment. `Const T *` rejects stores through the pointer. `T * Const` rejects reassignment of the pointer.

Integer operators use the width of the operands after conversion. Signed overflow wraps. Float operators use `Float_32` or `Float_64` arithmetic. Mixing an integer with a float converts the integer to float.

String literals compare as addresses. Content comparison belongs in library code.

## Calls and chains

```text
UInt_64 n = Add(90, 20) + Add(1, 1)
UInt_64 v = MakeOuter().inner.value
o.inner.value = 8
items[i].value = 11
heap[0].value = 7
```

Nested calls, member chains, and arithmetic after a call belong to the same expression. A class may overload `[]`. A load such as `bag[i]` calls that operator. Assignment `bag[i] = v` stores through the pointer or reference the operator returns.

## Multi-value results

A function that returns several values is used on the right of a multi-value assignment. A single destination may take the first return value:

```text
UInt_64 x, y = Pair(10, 20)
UInt_64 first = Pair(11, 12)
```

## Class operators

When the left operand is a class object, overloadable operators call the class method of that name. Pointer arithmetic on a class pointer moves the pointer. To invoke a class operator on a pointer object, dereference it first: `*p + b`.

A C-style cast such as `(UInt_64)obj` uses the class conversion operator when the operand is a class object or `this`.
