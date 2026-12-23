# Classes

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

## Object layout

A class object begins with an 8-byte type id. Fields follow, aligned to their size. Inherited fields keep the parent layout, including the parent's type-id word, and derived fields are appended.

`New Box(...)` allocates the class size, stores the type id, and runs the matching constructor.

A stack object is constructed with the class name as the type:

```text
Box local(4)
Box empty
Box alsoEmpty()
```

The compiler zeros the object, stores the type id, and calls the constructor. `Box empty` and `Box empty()` both call the default constructor.

A file-scope class object is constructed at startup. A declaration with constructor arguments runs that constructor before `Main`:

```text
Box g(4)
Box empty
```

`Box g(4)` calls `Box(UInt_64)`. `Box empty` calls the default constructor.

## Constructors

A constructor has the class name and a parameter list. Overloads are distinguished by parameter types and by `Move`.

```text
Box()
{
}

Box(UInt_64 v)
{
	this->value = v
}

Box(Move Box *src)
{
	this->value = src->value
	src->value = 0
}
```

If no constructor matches the arguments, compilation fails. A declaration with no argument list uses the constructor that takes no parameters.

`this` is a pointer to the object. Fields are written as `this->field` or, inside the class, by the field name.

## Destructors

A destructor is named `~` followed by the class name. It takes no parameters. A class has at most one destructor.

```text
Class Box
{
	UInt_64 value

	Box(UInt_64 v)
	{
		this->value = v
	}

	~Box()
	{
		this->value = 0
	}
}
```

The compiler calls the destructor when a stack object leaves its scope, when `Return` leaves the function, and when `Del` releases a heap object. Locals are destroyed in reverse order of construction. After the destructor body, class-typed fields are destroyed, then the base destructor runs. A destructor may release pointer fields with `Del` or `DelArr`. Pointer fields are left to that destructor body.

A derived class that needs destruction and defines no destructor still runs field and base destructors. `Del` uses the destructor of the pointer's class type.

Assignment destroys the destination object before the new value is written, unless the class defines an assignment operator.

A moved-from object is still destroyed. Leave it in a state the destructor can accept.

## Methods

```text
UInt_64 Get()
{
	Return this->value
}

Static UInt_64 Count()
{
	Return count
}
```

An instance method receives `this`. A method marked `Const` is written `Get() Const`. It may be called on a `Const` object and cannot modify `this`. See [Visibility, Static, and Const](Visibility-Static-and-Const).

A `Static` method has no `this`. Call it with `::` on the class name:

```text
Box::Count()
```

Inside the class, the short name `Count()` still works. `Box.Count()`, `box.Count()`, and `box->Count()` are rejected with `Static method 'Count' is called as Box::Count().`

Methods may be overloaded by parameter types. Two methods with the same name and the same parameters are rejected.

A method call needs an object, except for `Static` methods called as `Class::Method()`.

## Inheritance

```text
Class Animal
{
	Bool alive
}

Class Dog : Animal
{
	Bool loyal

	Dog()
	{
		this->alive = True
		this->loyal = True
	}
}
```

A derived class has one parent. A derived pointer may be stored in a parent pointer. `IsA` walks the type id against the class and its descendants. See [Reflection](Reflection).

## Access

Members are public by default. `Priv` is visible only inside the class. `Prot` is visible inside the class and its derived classes. See [Visibility, Static, and Const](Visibility-Static-and-Const).

## Heap and stack

```text
Box *heap = New Box(4)
heap->Get()
Del heap

Box stack(4)
stack.Get()
```

`Del` runs the destructor when the pointer's class needs one, then releases the heap object through the heap unit. Stack objects are destroyed when their scope ends.

`New Box[n]` allocates a class array, writes a count cookie, and default-constructs each element. `DelArr` destroys those elements from last to first, then releases the allocation. See [Memory and Heap](Memory-and-Heap).

## Class values

A class object can be initialized from another object, from `Move`, or from a function that returns the class:

```text
Buf a(4)
Buf b(Move a)
Buf c = Make(7)
c = Make(9)
```

A class may also convert to another type. See [Move, Copy, and Operator Overloads](Move-Copy-and-Operators).
