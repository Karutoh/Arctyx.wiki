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

## Truth

Zero is false. Any other value is true. `False` and `Null` are zero. `True` is 1.

`!x` is `True` when `x` is zero, `False`, or `Null`, and `False` otherwise.

```text
If (!False)
	Return 1
If (!p)
	Return 2
```

`~bits` is bitwise not. `~0` of a `UInt_64` is `18446744073709551615`.

## Arithmetic and comparison

Integer arithmetic uses the width of the operands. Overflow wraps. Signed and unsigned comparisons use the operand types.

Float arithmetic uses IEEE-754. Integers convert to float in mixed expressions.

`==` and `!=` on pointers compare addresses. `==` on two `Char_8 *` strings compares addresses.

Shifts are unchecked.

## Ternary

```text
UInt_64 t = 1 ? 7 : 9
```

`cond ? a : b` selects `a` when `cond` is nonzero and `b` otherwise.

## Increment

```text
++test
a++
++w
```

Prefix and postfix `++` and `--` update a local, a mutable global, or a class object that overloads the operator. For a class pointer, write `++*p` to invoke the class operator. `++p` on a class pointer moves the pointer.

## Indexing

```text
buf[i]
ptr[i]
bag[i]
bag[i] = v
rb[1] = 44
items[i].value
```

Built-in indexing scales by element size. A class `[]` overload is used when the left operand is a class object. Assignment through `[]` needs the overload to return a pointer or a reference. See [References](References).

## Class operators

When the left operand is a class object, an overloadable operator calls the class method of that name. Pointer arithmetic on a class pointer moves the pointer. Write `*p + b` to invoke a class operator through a pointer.

See [Move, Copy, and Operator Overloads](Move-Copy-and-Operators).

## Multi-value expressions

```text
UInt_64 x, y = Pair(10, 20)
UInt_64 first = Pair(11, 12)
```

A multi-value assignment needs a call on the right. A single destination takes the first return value.
