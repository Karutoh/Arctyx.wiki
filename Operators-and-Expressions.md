# Operators and Expressions

## Operator list

| Operator | Function |
| --- | --- |
| `=` | assignment |
| `+=` `-=` `*=` `/=` `%=` | arithmetic compound assignment |
| `&=` `\|=` `^=` `<<=` `>>=` | bitwise compound assignment |
| `+` `-` `*` `/` `%` | arithmetic |
| `++` `--` | increment and decrement, prefix or postfix |
| `<` `>` `<=` `>=` | relational comparison |
| `==` `!=` | equality comparison |
| `&&` `\|\|` | logical and, logical or |
| `!` | logical not |
| `&` `\|` `^` | bitwise and, or, xor |
| `~` | bitwise not |
| `<<` `>>` | shifts |
| `?:` | ternary selection |
| unary `&` | address-of |
| unary `*` | dereference |
| unary `-` `+` | sign |
| `.` `->` | member access |
| `::` | qualification |
| `[]` | indexing |
| `(T)` | cast |

## Meaning

Zero is false. Any other value is true.

`!x` is `True` when `x` is zero, `False`, or `Null`.

`~x` inverts integer bits.

`cond ? a : b` evaluates `a` when `cond` is nonzero and `b` otherwise.

Integer arithmetic uses the converted operand width. Signed overflow wraps. Division and remainder use the CPU instruction for the operand types. Float arithmetic uses `Float_32` or `Float_64`. Mixing integer and float converts the integer to float.

String comparison compares addresses.

`&&` evaluates the right operand only when the left operand is nonzero. `||` evaluates the right operand only when the left operand is zero. Both yield `True` or `False`.

## Precedence

Ternary is applied before binary operators. Binary precedence, lowest to highest:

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

Unary operators bind tighter than binary operators. Parentheses group subexpressions.

## Assignment

```text
n = n + 1
n += 3
++n
n++
*p = 20
items[i].value += 3
```

`Const` bindings reject assignment and increment. `Const T *` rejects stores. `T * Const` rejects pointer reassignment.

## Calls in expressions

```text
Add(90, 20) + Add(1, 1)
MakeOuter().inner.value
fp(4)
typed(5)
```

## Indexing and `[]` overloads

```text
buf[i]
ptr[i]
bag[i]
bag[i] = v
rb[1] = 44
```

Built-in indexing scales by element size. A class `[]` overload is used when the left operand is a class object. Assignment through `[]` needs the overload to return a pointer or a reference. See [References](References).

## Class operators

When the left operand is a class object, an overloadable operator calls the class method of that name. Pointer arithmetic on a class pointer moves the pointer. Write `*p + b` to invoke a class operator through a pointer.

## Multi-value expressions

```text
UInt_64 x, y = Pair(10, 20)
UInt_64 first = Pair(11, 12)
```

A multi-value assignment needs a call on the right. A single destination takes the first return value.
