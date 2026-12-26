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

## Interfaces

```text
Interface Named
{
	Virt UInt_64 Id() = Null
}
```

An `Interface` is an abstract type. Its methods are written `Virt Type Name(...) = Null`. An interface cannot be constructed. A concrete class that inherits an interface must implement those methods.

## Object layout

A class object begins with an 8-byte vptr. The vtable's first slot holds the type id used by `IsA` and `TypeOf`. Slot 1 holds the destructor. Later slots hold `Virt` methods and `Virt` operators or conversions. Fields follow the vptr, aligned to their size. Inherited fields keep the parent layout, including the vptr, and derived fields are appended.

Each compiled image owns its vtables and runs `$vtable_init` for the classes it instantiates. A shared-library consumer does not import `Class.$vtable`.

`New Box(...)` allocates the class size, stores the vptr, and runs the matching constructor.

A stack object is constructed with the class name as the type:

```text
Box local(4)
Box empty
Box alsoEmpty()
```

The compiler zeros the object, stores the vptr, and calls the constructor. `Box empty` and `Box empty()` both call the default constructor.

A file-scope class object is constructed at startup. A declaration with constructor arguments runs that constructor before `Main`:

```text
Box g(4)
Box empty
```

`Box g(4)` calls `Box(UInt_64)`. `Box empty` calls the default constructor.

Embedded class members are default-constructed with the enclosing object.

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

If no constructor matches the arguments, compilation fails. A declaration with no argument list uses the constructor that takes no parameters.

A derived constructor that needs a parent constructor other than the default one calls the parent by name:

```text
Dog(UInt_64 v)
{
	Animal(v)
	this->loyal = True
}
```

If the parent has a constructor that takes no parameters, the derived constructor may omit the parent call and the default parent constructor runs. If the parent requires arguments, the derived constructor must call `Parent(...)`. A constructor may call the parent at most once.

`this` is a pointer to the object. Fields are written as `this->field` or, inside the class, by the field name.

A class that still has a pure `Virt` method, or that is an `Interface`, cannot be constructed:

```text
Class 'Shape' is abstract.
Interface 'Named' cannot be constructed.
```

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

A derived class that needs destruction and defines no destructor still runs field and base destructors.

`Del` of a class pointer loads the destructor from vtable slot 1, so a base pointer such as `Animal *p = New Dog()` runs the derived destructor. `DelArr` of a class array does the same for each element, from last to first.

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

Virt UInt_64 Eat()
{
	Return 1
}

Virt UInt_64 Eat(UInt_64 n) = Null
```

An instance method receives `this`. A method marked `Const` is written `Get() Const`. It may be called on a `Const` object and cannot modify `this`. See [Visibility, Static, and Const](Visibility-Static-and-Const).

A `Static` method has no `this`. Call it with `::` on the class name:

```text
Box::Count()
```

Inside the class, the short name `Count()` still works. `Box.Count()`, `box.Count()`, and `box->Count()` are rejected with `Static method 'Count' is called as Box::Count().`

Methods may be overloaded by parameter types. Two methods with the same name and the same parameters are rejected.

A method call needs an object, except for `Static` methods called as `Class::Method()`.

A derived method may call a base implementation with `::`:

```text
Return Animal::Eat()
```

## Virtual methods

`Virt` is case-sensitive. Mark an instance method `Virt` so a derived class with the same name and the same parameters can override it. A call through a base pointer or interface pointer then dispatches to the derived implementation.

```text
Animal *jake = New Dog()
jake->Eat()
```

A non-`Virt` method binds to the static type of the pointer. If `Animal::Name()` is not `Virt`, `jake->Name()` calls `Animal.Name` even when `jake` points at a `Dog`.

A derived method with a new parameter list is a new overload. It does not replace the base method.

`Virt Type Name(...) = Null` declares a pure virtual method. Calling that method on a type that did not implement it is an error. A class with a remaining pure method is abstract.

A method may be `Virt` only if the inherited method of the same name and parameters is also `Virt`.

Operators and conversion operators may be `Virt` and overridden. Dispatch follows the object's vtable.

## Inheritance

```text
Class Animal
{
	Bool alive

	Virt UInt_64 Eat()
	{
		Return 1
	}
}

Class Dog : Animal
{
	Bool loyal

	Dog()
	{
		this->alive = True
		this->loyal = True
	}

	UInt_64 Eat()
	{
		Return 9
	}
}
```

A derived class inherits the parent's fields and methods. A derived pointer may be stored in a parent pointer. `IsA` walks the type id against the class and its descendants. See [Reflection](Reflection).

A class may inherit one class and any number of interfaces:

```text
Class Dog : Animal, Named, Tagged
```

Extra class parents are rejected:

```text
Class 'Hybrid' can inherit one class; extra parents must be interfaces.
```

A derived class inherits conversions from its parent.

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

`Del` runs the destructor through the object's vtable when the pointer names a class, then releases the heap object through the heap unit. Stack objects are destroyed when their scope ends.

`New Box[n]` allocates a class array, writes a count cookie, and default-constructs each element. An indexed class element uses `.` for fields, as in `items[i].value`. `DelArr` destroys those elements from last to first, then releases the allocation. See [Memory and Heap](Memory-and-Heap).

## Class values

A class object can be initialized from another object, from `Mv`, or from a function that returns the class:

```text
Buf a(4)
Buf b(Mv a)
Buf c = Make(7)
c = Make(9)
```

A class may also convert to another type. See [Move, Copy, and Operator Overloads](Move-Copy-and-Operators).
