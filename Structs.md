# Structs

```text
Struct Point
{
	UInt_64 x
	UInt_64 y
}

Struct Packed
{
	Priv UInt_64 secret
	Prot UInt_64 guarded
}

Point p
p.x = 3
Point *ptr = ...
```

A struct groups fields. The body brace is on the next line. Fields follow size alignment. A struct has no vptr, constructor, destructor, method, inheritance, `IsA`, or operator overload.

`Priv` members are visible inside the struct. `Prot` members are visible inside the struct. File-scope `Prot` is rejected.

Use `Class` when the type needs behavior. Struct member access is narrower than class member access. See [Current Limits](Current-Limits).
