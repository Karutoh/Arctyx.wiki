# Classes

Inheritance, `Virt`, and interfaces are on [Inheritance and Interfaces](Inheritance-and-Interfaces).

## Declaration

```text
Class Box
{
	UInt_64 value

	Box(UInt_64 v)
	{
		this->value = v
	}

	UInt_64 Get()
	{
		Return this->value
	}
}
```

The class header is followed by `{` on the next line. Members, constructors, destructors, methods, operator overloads, and conversion operators live in the class body.

A class declared inside a namespace is named with that namespace path in the symbol table. Source code may use the short name when the lookup is unambiguous.

## Object layout

A class object begins with an 8-byte vptr. Vtable slot 0 holds the type id used by `IsA` and `TypeOf`. Slot 1 holds the destructor. Later slots hold `Virt` methods, operators, and conversions. Fields follow the vptr, aligned to their size.

Each compiled image owns its vtables. A shared-library consumer does not import another image's vtable.

## Construction

```text
Box local(4)
Box empty
Box alsoEmpty()
Box *heap = New Box(4)
Box g(4)
```

`Box empty` and `Box empty()` both call the default constructor. The compiler zeros the object, stores the vptr, and calls the matching constructor. `New Box(...)` allocates the class size first.

A file-scope class object is constructed at startup. Embedded class members are default-constructed with the enclosing object.

If no constructor matches the arguments, compilation fails with `No matching constructor for Box.`

`this` is a pointer to the object. Fields are written as `this->field` or, inside the class, by the field name.

## Constructors

A constructor has the class name and a parameter list. Overloads are distinguished by parameter types and by `Mv`.

```text
Box()
{
}

Box(UInt_64 v)
{
	this->value = v
}

Box(Mv Box &src)
{
	this->value = src.value
	src.value = 0
}
```

A derived constructor calls the parent by name when the parent constructor needs arguments:

```text
Dog(UInt_64 v)
{
	Animal(v)
	this->loyal = True
}
```

If the parent has a constructor that takes no parameters, the derived constructor may omit the parent call. If the parent requires arguments, the derived constructor must call `Parent(...)`. A constructor may call the parent at most once.

Constructors cannot be `Const`.

## Destructors

```text
~Box()
{
	this->value = 0
}
```

A destructor is named `~` followed by the class name. It takes no parameters. A class has at most one destructor. Destructors cannot be `Const`.

The compiler calls the destructor when a stack object leaves its scope, when `Return` leaves the function, and when `Del` releases a heap object. Locals are destroyed in reverse order of construction. After the destructor body, class-typed fields are destroyed, then the base destructor runs.

A derived class that needs destruction and defines no destructor still runs field and base destructors. `Del` of a class pointer loads the destructor from the object's vtable, so a base pointer runs the derived destructor.

Assignment destroys the destination object before the new value is written, unless the class defines an assignment operator. A moved-from object is still destroyed.

Pointer fields are not released automatically. The destructor may call `Del` or `DelArr` on those fields.

## Methods

```text
UInt_64 Get() Const
{
	Return this->value
}

Static UInt_64 Count()
{
	Return count
}
```

An instance method receives `this`. A method marked `Const` may be called on a `Const` object and cannot modify `this`.

A `Static` method has no `this`. Call it as `Box::Count()`. Inside the class, `Count()` still works. `Box.Count()`, `box.Count()`, and `box->Count()` are rejected.

Methods may be overloaded by parameter types. Two methods with the same name and the same parameters are rejected. A method call needs an object, except for `Static` methods called as `Class::Method()`.

## Heap and stack

```text
Box *heap = New Box(4)
heap->Get()
Del heap

Box stack(4)
stack.Get()
```

`New Box[n]` allocates a class array, writes a count cookie, and default-constructs each element. `items[i].value` reads or writes an indexed class element. `DelArr` destroys those elements from last to first through each element's vtable.

## Class values

```text
Buf a(4)
Buf b(Mv a)
Buf c = Make(7)
c = Make(9)
```

A class object can be initialized from another object, from `Mv`, or from a function that returns the class. See [Move, Copy, and Operator Overloads](Move-Copy-and-Operators).
