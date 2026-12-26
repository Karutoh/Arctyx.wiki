# Structs

A struct groups fields:

```text
Struct Point
{
	UInt_64 x
	UInt_64 y
}

Point p
p.x = 3
p.y = 4
```

The struct header is followed by `{` on the next line. Field layout follows size alignment. Structs do not receive a class vptr, constructors, destructors, methods, inheritance, `IsA`, or operator overloads.

`Priv` and `Prot` may be written on struct members. `Prot` is valid only on class or struct members.

Prefer `Class` when the type needs behavior. Struct member access is narrower than class member access. See [Current Limits](Current-Limits).
