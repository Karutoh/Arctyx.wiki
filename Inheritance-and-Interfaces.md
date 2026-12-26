# Inheritance and Interfaces

## Class inheritance

```text
Class Animal
{
	UInt_64 tag

	Virt UInt_64 Eat()
	{
		Return 1
	}
}

Class Dog : Animal
{
	UInt_64 Eat()
	{
		Return 9
	}
}
```

A derived class inherits the parent's fields and methods. A parent field is accessed as `this->tag` or `d.tag`.

A class may inherit one class. Extra parents must be interfaces:

```text
Class Dog : Animal, Named, Tagged
```

`Class Hybrid : Animal, Vehicle` is rejected with `Class 'Hybrid' can inherit one class; extra parents must be interfaces.`

The class parent, when present, is written first.

## Overrides

A derived method overrides an inherited `Virt` method when the name and parameter list match. A different parameter list is a new overload.

```text
Virt UInt_64 Eat()
Virt UInt_64 Eat(UInt_64 n)
```

`Dog` may override `Eat()` and leave `Eat(UInt_64)` inherited. `Dog.Eat(2)` then calls the inherited virtual method.

A derived method that is marked `Virt` cannot override a non-virtual inherited method. The compiler reports `Method 'Name' cannot be Virt because the inherited method is not Virt.`

A non-virtual derived method with the same signature hides the base method for a derived receiver. A base pointer still calls the base method.

## Virtual dispatch

```text
Animal *jake = New Dog()
jake->Eat()
Del jake
```

When `Eat` is `Virt`, `jake->Eat()` calls `Dog.Eat()`. When `Name` is not `Virt`, `jake->Name()` calls `Animal.Name()`.

`Del jake` runs the derived destructor through vtable slot 1.

A derived method can call the base implementation:

```text
Return Animal::Eat()
```

An instance call such as `Eat()` inside `Dog` uses the same virtual dispatch as `this->Eat()`.

## Pure virtual methods

```text
Virt UInt_64 Eat() = Null
```

`= Null` declares a method with no body. A class with an unimplemented pure virtual method is abstract and cannot be constructed. Calling an undefined pure method reports `Cannot call undefined Virt method 'Name'.`

A derived class implements the method by declaring the same signature with a body.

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

	UInt_64 Tag()
	{
		Return 3
	}
}
```

An interface cannot be constructed. `New Named()` reports `Interface 'Named' cannot be constructed.`

A class that implements an interface may be used through an interface pointer:

```text
Dog d
Named *p = &d
p->Id()
```

## Parent constructors

```text
Dog(UInt_64 v)
{
	Animal(v)
	this->loyal = 4
}
```

See [Classes](Classes).

## `IsA`

```text
Bool isAnimal = IsA(animal, Animal)
Bool isDog = IsA(animal, Dog)
```

`IsA` is true for the runtime class and for every class or interface it inherits. See [Reflection](Reflection).
