# Classes

A class is the object type. It can hold fields, constructors, a destructor, methods, operators, and conversions. Inheritance and interfaces are on [Inheritance and Interfaces](Inheritance-and-Interfaces).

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

Write the body as a braced block. Fields and methods are public unless marked `Priv` or `Prot`.

A complete stack-and-heap use looks like this:

```text
Class Box
{
	UInt_64 value

	Box(UInt_64 v)
	{
		this->value = v
	}

	UInt_64 Get() Const
	{
		Return this->value
	}
}

UInt_8 Main()
{
	Box local(4)
	If (local.Get() != 4)
		Return 1

	Box *heap = New Box(4)
	If (heap->Get() != 4)
		Return 2
	Del heap
	Return 0
}
```

Use `.` on an object and `->` on a pointer.

## Layout

A class object begins with an 8-byte vptr. Fields follow, aligned to their size. `Sizeof(Box)` includes the vptr.

| Vtable slot | Contents |
| --- | --- |
| 0 | type id, used by `IsA` and `TypeOf` |
| 1 | destructor, or 0 when the class needs no destructor |
| 2 and later | `Virt` methods, operators, and conversions |

Each compiled image owns its vtables. See [Runtime and ABI](Runtime-and-ABI).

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

`Box empty` and `Box empty()` call the default constructor when one exists.

A stack object is zeroed, then its vptr is stored, then the constructor runs. Inside the constructor the compiler:

1. Calls `$vtable_init` if needed and stores this class's vptr.
2. Constructs the parent.
3. Stores this class's vptr again.
4. Zeros, stores a vptr, and default-constructs each embedded class field.
5. Runs the constructor body.

A heap `New Class(...)` stores the vptr on the allocated block and then calls the constructor. The constructor then follows the same parent, vptr, embedded-field, and body sequence.

```text
Class Inner
{
	UInt_64 value

	Inner()
	{
		this->value = 4
	}
}

Class Outer
{
	Inner inner

	Outer()
	{
	}
}

Outer o
If (o.inner.value != 4)
	Return 1
```

The embedded `inner` is default-constructed with `Outer`. `MakeOuter().inner.value` can read a field of a returned object.

A file-scope class object is constructed before `Main`.

A stack array of classes, such as `Inner items[2]`, default-constructs each element. `items[i].value` reads or writes an element field.

## Constructors

A constructor has the class name and a parameter list. Overloads differ by parameter types and by `Mv`.

```text
Box()
Box(UInt_64 v)
Box(Box &src)
Box(Mv Box &src)
```

Reference parameters are documented on [References](References).

No matching constructor reports `No matching constructor for Box.` Constructors cannot be `Const`.

If a derived class declares no constructor and the parent chain has one, the compiler generates an implicit default constructor that calls the parent default constructor. `Pup : Dog` in the inheritance tests uses that path: constructing `Pup` still runs `Animal()`.

A derived constructor may call the parent:

```text
Dog(UInt_64 v)
{
	Animal(v)
	this->loyal = 4
}
```

If the parent can be default-constructed, the call may be omitted. If the parent requires arguments, the constructor must call `Parent(...)`. The parent may be called at most once. The compiler reports `Constructor of 'Dog' must call 'Animal(...)'.` or `Constructor calls 'Animal' more than once.`

`this` is a pointer to the object. Inside a method, `this->value` and a bare `value` both name the field when the name is unambiguous.

## Destructors

```text
~Box()
```

A destructor takes no parameters. A class may have at most one. It cannot be `Const`. The name must match the class.

The compiler calls the destructor:

- when a stack object leaves its scope
- when `Return`, `Break`, or `Continue` leaves that scope
- when `Del` releases a heap class object
- when `DelArr` releases a heap class array

Locals are destroyed in reverse construction order. After `Box a(1)` then `Box b(2)`, `b` is destroyed first.

```text
Void UseStack()
{
	Box a(1)
	Box b(2)
}
```

After the destructor body, class-typed fields are destroyed, then the base destructor runs. `Dog` destruction runs `~Dog`, then `~Animal`.

`Del` of a class pointer uses vtable slot 1, so `Animal *p = New Dog(); Del p` runs `~Dog`.

If the class needs destruction and defines no assignment operator, assignment destroys the destination first and then copies or moves the source:

```text
Box live(5)
Box next(6)
live = next
```

That assignment destroys the old `live` before copying `next`. A class needs destruction when it has a destructor, a parent that needs destruction, or a class-typed field that needs destruction. A moved-from object is still destroyed. Pointer fields are released only if the destructor does so:

```text
~Buf()
{
	DelArr this->data
}
```

## Methods

Instance methods receive `this`. `Get() Const` may be called on a `Const` object and cannot modify `this`.

```text
UInt_64 Get() Const
{
	Return this->value
}
```

`Static` methods have no `this` and are called as `Box::Count()`. `Box.Count()` is rejected with `Static method 'Count' is called as Box::Count().`

Methods overload by parameter types. A call needs an object unless the method is `Static`. `'Get' needs an object.` is reported when the receiver is missing.

## Fields and access

Fields are public by default. `Priv` is visible only inside the class. `Prot` is visible in the class and derived classes. An instance `Const` field may be set in a constructor and cannot be assigned later.

## Heap arrays of classes

```text
Item *items = New Item[3]
items[0].value = 7
items[1].value = 11
items[1].Get()
items[1].value += 3
DelArr items
```

`New Item[3]` default-constructs three `Item` objects. `items[i].field` and `items[i].Method()` work on those elements. A field that holds a heap class array is accessed the same way: `holder.items[0].value`.

`DelArr items` destroys the elements last to first, then releases the allocation.

## Class values

```text
Buf a(4)
Buf b(Mv a)
Buf c = Make(7)
c = Make(9)
c = a
```

A class return uses a hidden result object. Passing a class by value copies it unless a copy constructor takes over. Passing `Mv a` selects the move constructor.

See [Move, Copy, and Operator Overloads](Move-Copy-and-Operators).
