# Reflection

Classes begin with an 8-byte vptr. Vtable slot 0 holds the type id. `IsA` and `TypeOf` load that vptr and then read the type id.

## `IsA`

```text
Bool ok = IsA(pointer, ClassName)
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

The compiled form is a declaration:

```text
Bool name = IsA(pointer, ClassName)
```

The first argument is a pointer local. The second argument is a known class name. The compiler walks every class whose runtime type is `ClassName` or a descendant of `ClassName` and compares the object's type id with those ids.

An unknown type fails with `IsA: unknown type "..."`. An unknown pointer fails with `IsA: unknown pointer "..."`.

## `TypeOf`

```text
UInt_64 id = TypeOf(pointer)
```

`TypeOf` returns the type id stored in the object's vtable. The value matches the class symbol id assigned during compilation. `TypeOf` returns `UInt_64`. Writing `Type *name = TypeOf(ptr)` is rejected.

## Upcast

```text
Dog *dog = New Dog()
Animal *animal = dog
```

The object keeps the derived vptr, so `IsA(animal, Dog)` remains `True`. A store that is not a valid upcast is rejected with `Cannot store "..." in "... *"`.

## Requirements

Reflection applies to `Class` objects, including interfaces, because interfaces are class types. Construction writes the vptr before user code runs. Structs do not carry a vptr.
