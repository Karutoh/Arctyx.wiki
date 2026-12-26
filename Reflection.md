# Reflection

Classes begin with an 8-byte vptr. Vtable slot 0 holds the type id. `IsA` and `TypeOf` load that vptr and then read the type id.

## IsA

```text
Bool IsA(pointer, ClassName)
```

`IsA` returns `True` when the object's type is the named class or a class derived from it.

```text
Dog *dog = New Dog()
Animal *animal = dog
Bool isAnimal = IsA(animal, Animal)
Bool isDog = IsA(animal, Dog)
Bool isBar = IsA(animal, Bar)
Del dog
```

The first argument is a pointer local. The second argument is a known class name. An unknown type fails with `IsA: unknown type "..."`. An unknown pointer fails with `IsA: unknown pointer "..."`.

## TypeOf

```text
UInt_64 id = TypeOf(dog)
```

`TypeOf` returns the type id stored in the object's vtable. The value matches the class symbol id assigned during compilation.

## Upcast

```text
Dog *dog = New Dog()
Animal *animal = dog
```

The object keeps the derived vptr, so `IsA(animal, Dog)` remains `True`. A store that is not a valid upcast is rejected.

## Requirements

Reflection applies to `Class` objects. Construction writes the vptr before user code runs. Structs do not carry a vptr.
