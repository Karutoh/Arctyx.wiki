# Inheritance and Interfaces

## Inherit a class

```text
Class Animal
{
	UInt_64 tag

	Animal()
	{
		this->tag = 7
	}

	Animal(UInt_64 v)
	{
		this->tag = v
	}

	Virt UInt_64 Eat()
	{
		Return 1
	}

	Virt UInt_64 Eat(UInt_64 n)
	{
		Return n + 10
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

	Dog(UInt_64 v)
	{
		Animal(v)
		this->loyal = 4
	}

	UInt_64 Eat()
	{
		Return 9
	}

	UInt_64 Eat(UInt_64 a, UInt_64 b)
	{
		Return a + b
	}

	UInt_64 Name()
	{
		Return 2
	}

	UInt_64 BaseEat()
	{
		Return Animal::Eat()
	}
}
```

The derived class inherits parent fields and methods. Parent layout, including the vptr, comes first. Derived fields follow.

```text
Dog d
Animal *a = &d
Animal *heap = New Dog()
```

The object keeps the derived vptr after an upcast. `IsA(a, Animal)` and `IsA(a, Dog)` are both `True`.

## One class parent

```text
Class Dog : Animal, Named, Tagged
```

A class may inherit one class and any number of interfaces. A second class parent is rejected. The first name in the parent list is stored as the class parent. Later names must be interfaces.

## Overload versus override

| Derived method | Result |
| --- | --- |
| New parameter list | New overload. The base method remains callable |
| Same name and same parameters, base is `Virt` | Override. Calls through a base pointer dispatch to the derived method |
| Same name and same parameters, base is not `Virt` | Hides the base method for the derived static type. A base pointer still calls the base method |

```text
a->Eat()    // Dog.Eat if Eat is Virt
a->Name()   // Animal.Name if Name is not Virt
d.Eat(2, 3) // Dog overload
d.Eat(2)    // inherited Animal.Eat(UInt_64), unless Dog overrides that signature
Animal::Eat()
```

## `Virt`

`Virt` marks an instance method, operator, or conversion for dynamic dispatch.

```text
Virt UInt_64 Eat()
Virt UInt_64 +(Num *o)
Virt UInt_64()
Virt UInt_64 Eat() = Null
```

`= Null` makes the method pure. A class with a remaining pure method is abstract and cannot be constructed. Calling an unimplemented pure method is an error.

A derived method may be `Virt` only if there is no inherited method of that signature, or the inherited method is also `Virt`.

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

Named *p = &d
p->Id()
```

An interface cannot be constructed. A concrete class that inherits an interface implements those methods.

## Construction and destruction

Derived construction runs the parent constructor first. Destruction runs the derived destructor, then fields, then the parent destructor. `Del` through a base pointer uses the derived vtable destructor.

## Conversions and operators

A derived class inherits parent conversions. `Virt` operators and conversions dispatch through the object vtable. See [Move, Copy, and Operator Overloads](Move-Copy-and-Operators).
