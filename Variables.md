# Variables

A variable is a named storage location. This chapter covers locals, globals, and the initializers those names accept.

## Locals

```text
UInt_64 n = 4
UInt_64 m
Float_64 x = 1.5
Bool ok = True
UInt_8 test = 5, a = 2
Const UInt_64 k = 7
Static UInt_64 calls = 0
```

A local belongs to the block that declares it. Several locals of the same type may share a declaration. A scalar without an initializer keeps whatever bits the storage already holds. A `Const` local needs an initializer. Assignment to a `Const` local reports `Cannot assign to Const 'k'.`

A `Static` local lives in `.data`, is initialized once, and keeps its value across calls.

A reference local is written `UInt_64 &r = n` and is documented on [References](References).

## Globals

```text
UInt_64 counter = 0
Float_64 g = 1.5
UInt_8 table[4] = {10, 20, 30, 40}
Const UInt_64 tag = 9
Box gbox(4)
```

Globals live in `.data` for the life of the program. A file-scope `Const` needs a literal initializer, and that value is an immediate. A class global is constructed before `Main`.

## String-initialized arrays

```text
Char_8 text[] = "x64"
Return text
```

Those arrays live in `.data`, so the returned address remains valid after the function returns. Returning the address of an ordinary stack local is unsafe.

## What comes next

Addresses and dereference are on [Pointers](Pointers). Indexed storage is on [Arrays](Arrays). `Const` bindings and `Const` pointers are on [Access, static, and const](Access-Static-and-Const).
