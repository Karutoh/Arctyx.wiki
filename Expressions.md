# Expressions

An expression produces a value. This chapter covers the operators the language plugin registers, then the forms that need a class object.

## Truth, not, and bitwise not

Zero is false. Any other value is true. `True` is 1. `False` and `Null` are 0.

`tests/not_op.arc` checks logical not:

```text
If (!False != True)
	Return 1
If (!0 != True)
	Return 3
UInt_64 *p = Null
If (!p != True)
	Return 11
```

`!x` is `True` when `x` is zero, `False`, or `Null`, and `False` otherwise. `!!True` is `True`.

`~bits` is bitwise not. `~0` of a `UInt_64` is `18446744073709551615`.

## Arithmetic, comparison, and assignment

| Operator | Role |
| --- | --- |
| `=` | assignment |
| `+=` `-=` `*=` `/=` `%=` | arithmetic compound assignment |
| `&=` `\|=` `^=` `<<=` `>>=` | bitwise compound assignment |
| `+` `-` `*` `/` `%` | arithmetic |
| `++` `--` | increment and decrement, prefix or postfix |
| `<` `>` `<=` `>=` `==` `!=` | comparison |
| `&&` `\|\|` `!` | logical |
| `&` `\|` `^` `~` `<<` `>>` | bitwise and shifts |
| `?:` | ternary |
| unary `&` `*` `-` `+` | address, dereference, sign |
| `.` `->` `::` `[]` | access |
| `(T)` | cast |

Integer overflow wraps. Signed and unsigned comparisons use the operand types. Float arithmetic is IEEE-754. `==` on pointers compares addresses, including `Char_8 *`. Shifts are unchecked.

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

Prefix and postfix `++` and `--` update a local, a mutable global, or a class object that overloads the operator.

## Indexing

```text
buf[i]
ptr[i]
bag[i]
bag[i] = v
items[i].value
```

Built-in indexing scales by element size. A class `[]` overload is used when the left operand is a class object. Assignment through `[]` needs a pointer or reference return. See [References](References).

## Multi-value results

```text
UInt_64 x, y = Pair(10, 20)
UInt_64 first = Pair(11, 12)
```

A multi-value assignment needs a call on the right. A single destination takes the first return value. Counts have to match.

## Class operators

When the left operand is a class object, an overloadable operator calls the class method of that name. Pointer arithmetic on a class pointer moves the pointer. `p + b` reports `Pointer arithmetic needs an integer offset. Dereference the pointer to use a class operator.` Write `*p + b`.

[Moves, copies, and operators](Moves-Copies-and-Operators) lists the overload forms.
