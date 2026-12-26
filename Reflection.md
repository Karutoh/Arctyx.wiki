# Reflection

## `IsA`

```text
Dog *dog = New Dog(True)
Animal *animal = dog
Bool isAnimal = IsA(animal, Animal)
Bool isDog = IsA(animal, Dog)
Bool isBar = IsA(animal, Bar)
Del dog
```

`IsA(pointer, Type)` returns `Bool`. It is `True` when the object's runtime type is `Type`, or when the runtime type inherits or implements `Type`.

The first argument is a named pointer. The second argument is a class or interface name.

```text
IsA: unknown type "Name".
IsA: unknown pointer "name".
```

`IsA` reads the object's vptr, then the type id in vtable slot 0. See [Runtime and ABI](Runtime-and-ABI).

## `TypeOf`

```text
UInt_64 dogType = TypeOf(dog)
```

`TypeOf(pointer)` returns the runtime type id as `UInt_64`. Each class has its own id. The id is meaningful inside the image that instantiated the class.

`TypeOf` takes a named pointer local.

## Limits

`IsA` and `TypeOf` work on class and interface pointers. They do not inspect primitives or structs. See [Current Limits](Current-Limits).
