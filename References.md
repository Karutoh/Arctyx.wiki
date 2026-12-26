# References

A reference is another name for an existing object. Write `T &`. Using the name reads or writes the referred object. The binding itself is an 8-byte address. A reference is not a pointer: a class reference uses `.` for members, as in `src.len`.

## Bind a local

`tests/lang_features.arc` aliases an integer and then writes through the alias:

```text
UInt_64 x = 3
UInt_64 &r = x
r = 12
If (x != 12)
	Return 26
```

After `r = 12`, `x` is `12`. `Sizeof(r)` of that reference local is `8`. In an expression, a primitive reference yields the referred value.

The initializer has to be an lvalue. These forms are accepted:

```text
UInt_64 &r = x
UInt_64 &s = r
UInt_64 &field = obj.value
UInt_64 &fromPtr = ptr->value
UInt_64 &slot = items[i]
UInt_64 &memberSlot = obj.items[i]
UInt_64 &own = this->value
```

`s` bound from `r` aliases the same object as `r`. A temporary, a literal, or a cast reports `Reference initializer must be an lvalue.`

Assignment through a reference writes the referred object. Increment and decrement of a primitive reference also write the referred object.

## Pass a reference argument

```text
Void Inc(UInt_64 &n)
{
	n = n + 1
}

UInt_64 x = 3
Inc(x)
```

The call passes the address of an lvalue. Call `Inc(x)` with the object name. Call a pointer parameter with an address, as in `Fill(&x)`.

A temporary or a cast reports `Reference argument must be an lvalue.` `Mv` is stripped before that check, so `Buf(Mv a)` may pass a named object.

A reference parameter is distinct from a value parameter and from a pointer parameter. The compiler mangles a reference parameter with a `$R` suffix. `.arclib` format 6 records whether a parameter is a reference.

## Return a reference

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

`operator[]` may return a pointer or a reference, and then assignment through the index is allowed:

```text
rb[1] = 44
```

If `operator[]` returns neither, assignment reports `[] assignment needs a pointer or reference return from operator[].`

## Class references

```text
Box copy(Box &src)
Buf b(Mv Buf &src)
Void =(Mv Buf &src)
```

A copy constructor may take `Class &`. A move constructor and move assignment take `Mv Class &`. A pointer form such as `Mv Buf *src` reports `Mv parameters are references. Write 'Mv Buf &name'.`

Passing a named class object to `Box &` binds that object by address. The callee reads and writes the caller's object. Assignment to a class reference uses the class assignment path, including copy, move, and `operator=`.

## ABI

A reference parameter is passed as the address of the referred object. See [Process and ABI](Process-and-ABI). Move syntax is on [Moves, copies, and operators](Moves-Copies-and-Operators).
