# Structs

A struct groups fields. It is the type to use when the value needs named members and does not need construction, dispatch, or operators.

## Declare and access fields

```text
Struct Point
{
	UInt_64 x
	UInt_64 y
}

Point p
p.x = 3
Point *q = &p
q->y = 4
```

Nested field access uses `.` or `->`. Fields are public unless marked `Priv` or `Prot`. `Static` and `Const` may appear on struct fields.

The sample program in `Main.arc` also writes a struct with semicolons after fields:

```text
Struct Test
{
	Bool a;
	Bool b;
}
```

Statements may end at `;`, so that form is accepted.

## What a struct is not

A struct has no vptr. `Sizeof` of a struct is the layout size of the fields. A struct has no constructor, destructor, method, inheritance, `IsA`, or operator overload. Use [Objects](Objects) when the type needs those.

Struct templates use the same `Name<Args>` form as class templates:

```text
Struct Pair<T>
{
	T first
	T second
}

Pair<UInt_64> n
```

See [Templates](Templates).
