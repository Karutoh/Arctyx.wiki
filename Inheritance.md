# Inheritance

A derived class inherits fields and methods from one class parent and may implement any number of interfaces. `tests/inheritance.arc` is the walkthrough for this chapter.

## Inherit one class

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

`Dog d()` constructs `Animal` first, so `d.tag` is `7` and `d.loyal` is `3`. A parent field is accessed as `this->tag` or `d.tag`.

A class may inherit one class. Extra parents have to be interfaces:

```text
Class Dog : Animal, Named, Tagged
```

`Class Hybrid : Animal, Vehicle` reports `Class 'Hybrid' can inherit one class; extra parents must be interfaces.` The class parent, when present, is written first.

## Override a virtual method

A derived method overrides an inherited `Virt` method when the name and parameter list match. The derived method does not have to repeat `Virt`. A different parameter list is a new overload.

`Animal` in the inheritance test also declares `Virt Eat(UInt_64 n)`. `Dog` overrides `Eat()` and adds `Eat(UInt_64 a, UInt_64 b)`. Then:

```text
If (d.Eat() != 9)
	Return 4
If (d.Eat(2) != 12)
	Return 5
If (d.Eat(2, 3) != 5)
	Return 6
```

`d.Eat(2)` calls the inherited virtual `Eat(UInt_64)`. `d.Eat(2, 3)` calls the new `Dog` overload.

A derived method marked `Virt` cannot override a non-virtual inherited method. The compiler reports `Method 'Name' cannot be Virt because the inherited method is not Virt.`

A non-virtual derived method with the same signature hides the base method for a derived receiver. `d.Name()` is `2`. An `Animal *` still calls `Animal.Name()`, which is `1`.

## Dispatch through a base pointer

```text
Animal *jake = New Dog()
If (jake->Eat() != 9)
	Return 22
Del jake
```

When `Eat` is `Virt`, `jake->Eat()` calls `Dog.Eat()`. When `Name` is not `Virt`, `jake->Name()` calls `Animal.Name()`. `Del jake` runs the derived destructor through the vtable destructor slot.

A derived method can call the base implementation with `Animal::Eat()`. An instance call such as `Eat()` inside `Dog` uses the same virtual dispatch as `this->Eat()`. `InheritedEat()` in the test returns `9`. `BaseEat()` returns `1`.

## Pure virtual methods

```text
Class Beast
{
	Virt UInt_64 Eat() = Null
}

Class Hound : Beast
{
	UInt_64 Eat()
	{
		Return 4
	}
}
```

`= Null` declares a method with no body. A class with an unimplemented pure virtual method is abstract and cannot be constructed. Calling an undefined pure method reports `Cannot call undefined Virt method 'Name'.` `Hound` implements `Eat`, and both `Hound` and `Beast *` return `4`.

## Interfaces

```text
Interface Named
{
	Virt UInt_64 Id() = Null
}

Class Dog : Named, Tagged
{
	UInt_64 Id()
	{
		Return 9
	}
}

Dog d
Named *p = &d
If (p->Id() != 9)
	Return 28
```

An interface cannot be constructed. `New Named()` reports `Interface 'Named' cannot be constructed.`

## Parent constructors and `IsA`

```text
Dog(UInt_64 v)
{
	Animal(v)
	this->loyal = 4
}
```

[Objects](Objects) covers the constructor rules. [Runtime type checks](Runtime-Type-Checks) covers `IsA` on a base pointer.
