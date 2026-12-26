# References

A reference names an existing object. The spelling is `T &`. Uses of the name read or write the referred object. The binding itself is stored as an 8-byte address. The compiler does not treat a reference as a pointer: a class reference uses `.` for members, as in `src.len`.

## Reference locals

```text
UInt_64 x = 3
UInt_64 &r = x
r = 12
```

`r` aliases `x`. After `r = 12`, `x` is `12`.

A reference local needs an lvalue initializer:

```text
UInt_64 &r = x
UInt_64 &s = r
UInt_64 &field = obj.value
UInt_64 &fromPtr = ptr->value
UInt_64 &slot = items[i]
UInt_64 &memberSlot = obj.items[i]
UInt_64 &own = this->value
```

`s` bound from `r` aliases the same object as `r`.

Accepted lvalues are a local or global name, a member written with `.` or `->`, an array index, a member index such as `obj.items[i]`, and `this->member`. A temporary, a literal, and a cast are rejected with `Reference initializer must be an lvalue.`

In an expression, a primitive reference yields the referred value. `n = r` copies the referred integer. `Sizeof(r)` of a reference local is 8.

A class reference local aliases the class object. Members use `.`, as in `copy.value`.

Assignment through a reference writes the referred object. Increment and decrement of a primitive reference also write the referred object.

## Parameters

```text
Void Inc(UInt_64 &n)
{
	n = n + 1
}

UInt_64 x = 3
Inc(x)
```

The call passes the address of an lvalue. A temporary or a cast is rejected with `Reference argument must be an lvalue.` `Mv` is stripped before that lvalue check, so `Buf(Mv a)` may pass a named object.

```text
Box copy(Box &src)
Buf(Mv Buf &src)
Void =(Mv Buf &src)
```

Copy constructors may take `Class &`. Move constructors and move assignment take `Mv Class &`. See [Move, Copy, and Operator Overloads](Move-Copy-and-Operators).

Call a reference parameter with the object name, as in `Inc(x)`. Call a pointer parameter with an address, as in `Fill(&x)`.

## Returns

```text
UInt_64 &At(UInt_64 i)
{
	Return slots[i]
}

UInt_64 &[](UInt_64 i)
{
	If (i == 0)
		Return this->a
	Return this->b
}
```

A reference return needs an lvalue. A temporary reports `Reference return needs an lvalue.`

An `operator[]` that returns a pointer or a reference can be assigned through:

```text
rb[1] = 44
```

If `operator[]` returns neither, assignment reports `[] assignment needs a pointer or reference return from operator[].`

## Class references

```text
Box copy(Box &src)
Buf b(Mv Buf &src)
```

A class reference parameter uses `.` for members, as in `src.len`. Passing a named class object to `Box &` binds that object by address, and the callee reads and writes the caller's object.

Assignment to a class reference uses the class assignment path, including copy, move, and `operator=`.

## Overloads and libraries

A reference parameter is distinct from a value parameter and from a pointer parameter. The compiler mangles a reference parameter with a `$R` suffix.

`.arclib` format version 6 records whether a parameter is a reference. See [Includes and Libraries](Includes-and-Libraries).

## ABI

A reference parameter is passed as the address of the referred object. See [Runtime and ABI](Runtime-and-ABI).
