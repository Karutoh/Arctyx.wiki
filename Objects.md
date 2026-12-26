# Objects

A class is the object type. It holds fields, constructors, an optional destructor, methods, operators, and conversions. Inheritance is the next chapter.

## Write a class and use it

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

Use `.` on an object and `->` on a pointer. A class object begins with an 8-byte vptr. Fields follow, aligned to their size. `Sizeof(Box)` includes the vptr.

The vtable slots are:

1. type id, used by `IsA` and `TypeOf`
2. destructor, or 0 when the class needs no destructor
3. `Virt` methods, operators, and conversions from slot 2 onward

## Create an object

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

A stack object is zeroed, then its vptr is stored, then the constructor runs. Inside the constructor the compiler calls `$vtable_init` if needed, stores this class's vptr, constructs the parent, stores this class's vptr again, constructs each embedded class field, and then runs the constructor body.

A heap `New Class(...)` stores the vptr on the allocated block and then calls the constructor. The constructor then follows that same parent, vptr, embedded-field, and body sequence.

`tests/lang_features.arc` shows an embedded field:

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
	Return 15
If (MakeOuter().inner.value != 4)
	Return 17
```

A file-scope class object is constructed before `Main`. A stack array of classes default-constructs each element.

## Constructors

A constructor has the class name and a parameter list. Overloads differ by parameter types and by `Mv`:

```text
Box()
Box(UInt_64 v)
Box(Box &src)
Box(Mv Box &src)
```

No matching constructor reports `No matching constructor for Box.` Constructors cannot be `Const`.

If a derived class declares no constructor and the parent chain has one, the compiler generates an implicit default constructor that calls the parent default constructor. `Pup : Dog` in `tests/inheritance.arc` uses that path: constructing `Pup` still runs `Animal()`.

A derived constructor may call the parent:

```text
Dog(UInt_64 v)
{
	Animal(v)
	this->loyal = 4
}
```

If the parent needs arguments, the constructor has to call `Parent(...)`. The parent may be called at most once.

`this` is a pointer to the object. Inside a method, `this->value` and a bare `value` both name the field when the name is unambiguous.

## Destructors

```text
~Box()
```

A destructor takes no parameters. A class may have at most one. It cannot be `Const`. The name has to match the class.

The compiler calls the destructor when a stack object leaves its scope, when `Return`, `Break`, or `Continue` leaves that scope, when `Del` releases a heap class object, and when `DelArr` releases a heap class array.

Locals are destroyed in reverse construction order. `tests/destructors.arc` constructs `Box a(1)` then `Box b(2)` and observes destructor order `21`. After the destructor body, class-typed fields are destroyed, then the base destructor runs. `UseDog()` records `110`: `100` from `~Dog` plus `10` from `~Animal`.

`Del` of a class pointer uses the vtable destructor slot, so `Animal *p = New Dog(); Del p` runs `~Dog`.

If the class needs destruction and defines no assignment operator, assignment destroys the destination first and then copies or moves the source:

```text
Box live(5)
Box next(6)
live = next
```

That assignment destroys the old `live` before copying `next`. A class needs destruction when it has a destructor, a parent that needs destruction, or a class-typed field that needs destruction. A moved-from object is still destroyed. Pointer fields are released only if the destructor does so.

## Methods, fields, and heap arrays

Instance methods receive `this`. `Get() Const` may be called on a `Const` object and cannot modify `this`. `Static` methods have no `this` and are called as `Box::Count()`.

Fields are public by default. `Priv` is visible only inside the class. `Prot` is visible in the class and derived classes. An instance `Const` field may be set in a constructor and cannot be assigned later.

```text
Item *items = New Item[3]
items[0].value = 7
items[1].Get()
DelArr items
```

`New Item[3]` default-constructs three `Item` objects. `DelArr` destroys them last to first.

## Class values

```text
Buf a(4)
Buf b(Mv a)
Buf c = Make(7)
c = Make(9)
c = a
```

A class return uses a hidden result object. Passing a class by value copies it unless a copy constructor takes over. Passing `Mv a` selects the move constructor. See [Moves, copies, and operators](Moves-Copies-and-Operators).
