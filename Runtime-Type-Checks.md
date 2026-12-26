# Runtime type checks

`IsA` and `TypeOf` inspect a class or interface pointer at runtime. The sample program in `Main.arc` is the walkthrough.

## `IsA`

```text
Dog *dog = New Dog(True)
Animal *animal = dog
Bool isAnimal = IsA(animal, Animal)
Bool isDog = IsA(animal, Dog)
Bool isBar = IsA(animal, Bar)
Del dog
```

`IsA(pointer, Type)` returns `Bool`. It is `True` when the object's runtime type is `Type`, or when the runtime type inherits or implements `Type`. `isAnimal` and `isDog` are true for a `Dog`. `isBar` is false.

The first argument is a named pointer local. The second argument is a class or interface name. Unknown names report `IsA: unknown type "Name".` or `IsA: unknown pointer "name".`

`IsA` reads the object's vptr, then the type id in the first vtable slot. Inheritance of classes and interfaces both count. See [Inheritance](Inheritance).

## `TypeOf`

```text
UInt_64 dogType = TypeOf(dog)
```

`TypeOf(pointer)` returns the runtime type id as `UInt_64`. Each class has its own id. The id is meaningful inside the image that instantiated the class. `TypeOf` also takes a named pointer local.

## Limits

`IsA` and `TypeOf` work on class and interface pointers. They do not inspect primitives or structs.
