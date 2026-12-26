# Structs

```text
Struct Point
{
	UInt_64 x
	UInt_64 y
}

Struct Test
{
	Bool a;
	Bool b;
}
```

A struct groups fields. Nested field access uses `.` or `->`.

```text
Point p
p.x = 3
Point *q = &p
q->y = 4
```

Fields are public unless marked `Priv` or `Prot`. `Static` and `Const` may appear on struct fields. `Prot` is valid on class or struct members.

`Sizeof(Point)` is the layout size of the fields. A struct has no vptr, so that size does not include the 8-byte class header.

A struct has no constructor, destructor, method, inheritance, `IsA`, or operator overload. A declaration such as `Point p(1, 2)` is not the struct model. Use `Class` when the type needs construction, dispatch, or operators.

Struct templates use the same `Name<Args>` form as class templates:

```text
Struct Pair<T>
{
	T first
	T second
}

Pair<UInt_64> n
```

See [Templates and Aliases](Templates-and-Aliases).
