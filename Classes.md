# Classes

Inheritance and interfaces are on [Inheritance and Interfaces](Inheritance-and-Interfaces).

## Declaration

```text
Class Box
{
	UInt_64 value
	Priv UInt_64 secret
	Static UInt_64 count
	Const UInt_64 tag

	Box()
	{
		count = count + 1
	}

	Box(UInt_64 v)
	{
		this->value = v
		this->tag = v
	}

	~Box()
	{
		this->value = 0
	}

	UInt_64 Get() Const
	{
		Return this->value
	}

	Void Set(UInt_64 v)
	{
		this->value = v
	}

	Static UInt_64 Count()
	{
		Return count
	}
}
```

The body may contain fields, constructors, one destructor, methods, operator overloads, and conversion operators.

## Layout

A class object begins with an 8-byte vptr. Fields follow, aligned to their size.

| Vtable slot | Contents |
| --- | --- |
| 0 | type id |
| 1 | destructor, or 0 |
| 2+ | `Virt` methods, operators, and conversions |

Each compiled image owns its vtables.

## Creating objects

```text
Box local(4)
Box empty
Box alsoEmpty()
Box copy = local
Box *heap = New Box(4)
Box g(4)
Inner items[2]
Inner *heapItems = New Inner[2]
```

`Box empty` and `Box empty()` call the default constructor. Construction zeros the object, stores the vptr, default-constructs embedded class members, then calls the matching constructor.

A file-scope class object is constructed before `Main`.

## Constructors

A constructor has the class name and a parameter list. Overloads differ by parameter types and by `Mv`.

```text
Box()
Box(UInt_64 v)
Box(Box &src)
Box(Mv Box &src)
```

Reference parameters are documented on [References](References).

No matching constructor is an error. Constructors cannot be `Const`. If a derived class declares no constructor and the parent chain has one, the compiler generates an implicit default constructor that calls the parent default constructor.

A derived constructor may call the parent:

```text
Dog(UInt_64 v)
{
	Animal(v)
}
```

If the parent can be default-constructed, the call may be omitted. If the parent requires arguments, the call is required. The parent may be called at most once.

`this` is a pointer to the object.

## Destructors

```text
~Box()
```

Takes no parameters. At most one per class. Cannot be `Const`.

Called when a stack object leaves scope, when `Return` leaves the function, and when `Del` or `DelArr` releases a heap class object or class array. Locals are destroyed in reverse construction order. After the destructor body, class-typed fields are destroyed, then the base destructor runs.

`Del` of a class pointer uses the vtable destructor, so a base pointer runs the derived destructor.

If the class needs destruction and defines no assignment operator, assignment destroys the destination first and then copies or moves the source. A class needs destruction when it has a destructor, a parent that needs destruction, or a class-typed field that needs destruction. A moved-from object is still destroyed. Pointer fields are released only if the destructor does so.

## Methods

Instance methods receive `this`. `Get() Const` may be called on a `Const` object.

`Static` methods have no `this` and are called as `Box::Count()`. Dotted static calls are rejected.

Methods overload by parameter types. A call needs an object unless the method is `Static`.

## Fields and access

Fields are public by default. `Priv` and `Prot` restrict access. An instance `Const` field may be set in a constructor.

## Heap arrays of classes

```text
Item *items = New Item[3]
items[0].value = 7
items[1].Get()
DelArr items
```

## Class values

```text
Buf a(4)
Buf b(Mv a)
Buf c = Make(7)
c = Make(9)
c = a
```

See [Move, Copy, and Operator Overloads](Move-Copy-and-Operators).
