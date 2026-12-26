# Inheritance and Interfaces

## Class inheritance

```text
Class Animal
{
	UInt_64 tag

	Animal()
	{
		this->tag = 7
	}

	Virt UInt_64 Eat()
	{
		Return 1
	}

	UInt_64 Name()
	{
		Return 1
	}
}

Class Dog : Animal
{
	UInt_64 loyal

	Dog()
	{
		this->loyal = 3
	}

	UInt_64 Eat()
	{
		Return 9
	}

	UInt_64 Name()
	{
		Return 2
	}
}
```

A derived class inherits the parent's fields and methods. Inherited fields keep the parent layout, including the vptr. Derived fields are appended.

A derived pointer may be stored in a parent pointer. The object keeps the derived vptr, so `IsA(animal, Dog)` remains `True` after an upcast.

A derived method may call a base implementation:

```text
Return Animal::Eat()
```

## One class parent

A class may inherit one class and any number of interfaces:

```text
Class Dog : Animal, Named, Tagged
```

A second class parent is rejected:

```text
Class 'Hybrid' can inherit one class; extra parents must be interfaces.
```

The first parent in the list is stored as the class parent. Later parents must be interfaces.

## Construction and destruction

A derived constructor may call the parent constructor by name. If that call is omitted, the default parent constructor runs. If the parent requires arguments, the call is required.

Destruction runs the derived destructor, then class-typed fields, then the base destructor. `Del` of a base pointer dispatches the destructor through the object's vtable.

## Overloads and overrides

A derived method with a **new** parameter list is a new overload. Both methods remain callable.

A derived method with the **same** name and the **same** parameters overrides the inherited method:

- If the base method is `Virt`, a call through a base pointer or interface pointer dispatches to the derived implementation.
- If the base method is not `Virt`, the call binds to the static type of the pointer. `animal->Name()` calls `Animal.Name` even when `animal` points at a `Dog`.

A method may be marked `Virt` only if the inherited method of the same name and parameters is also `Virt`, or if there is no inherited method of that signature.

## Virtual methods

`Virt` is case-sensitive. It is valid only on instance methods, including operators and conversion operators.

```text
Animal *jake = New Dog()
If (jake->Eat() != 9)
	Return 1
```

`Virt Type Name(...) = Null` declares a pure virtual method. Calling that method on a type that did not implement it is an error. A class with a remaining pure method is abstract and cannot be constructed.

Operators and conversions marked `Virt` dispatch through the object's vtable. A non-`Virt` operator binds to the static type of the pointer. Pointer arithmetic still moves a class pointer; dereference the pointer to invoke a class operator: `*p + b`.

## Interfaces

```text
Interface Named
{
	Virt UInt_64 Id() = Null
}

Interface Tagged
{
	Virt UInt_64 Tag() = Null
}

Class Dog : Named, Tagged
{
	UInt_64 Id()
	{
		Return 9
	}

	UInt_64 Tag()
	{
		Return 3
	}
}
```

An `Interface` is an abstract type. Its methods are written `Virt Type Name(...) = Null`. An interface cannot be constructed. A concrete class that inherits an interface must implement those methods.

```text
Dog d
Named *p = &d
If (p->Id() != 9)
	Return 1
```

## Conversions

A derived class inherits conversions from its parent. A `Virt` conversion dispatches through the object's vtable. See [Move, Copy, and Operator Overloads](Move-Copy-and-Operators).
