# Compile errors

A language error includes the source file and line when that location is known, as in `Main.arc:12: Cannot assign to Const 'n'.` A failed compile returns a non-zero process status when the tool can detect the failure.

Command-line failures are on [Command line](Command-Line). Linker failures are on [Includes and linking](Includes-and-Linking).

## Read the first error

Confirm flags come before the input path. Confirm `--arch` and `--target`. Pass `--heap` when the heap unit is not next to `ArctyxTools`. Read the first language or linker error. Later messages are often consequences of that first failure. For include and tag problems, compile the untagged name and let the compiler select the file.

## Names and source form

- `Unterminated string literal.` / `Unterminated character literal.`
- `Characters cannot extend to more than one.`
- `'name' is not valid; the keyword is 'Keyword'.`
- `'name' is not valid; the primitive is 'Type'.`
- `'name' is not valid; use 'True'.` also covers `False`, `Null`, and `this`
- `Pub is not a keyword. Declarations are public unless marked Priv or Prot.`
- `#library was removed; pass the library on the command line or list library= in the project file.`
- `Invalid #include.` / `Unterminated #include path.` / `Could not open include "..."`
- `Unknown type 'T'.`
- `Declaration parsing failed.`

## Declarations, visibility, and const

- Duplicate `Priv`, `Prot`, `Static`, `Const`, or `Virt`
- `A declaration cannot be both Priv and Prot.`
- `Prot is only valid on class or struct members.`
- `Virt is only valid on instance methods.`
- `Only instance methods can be marked Const.`
- `Const 'name' needs an initializer.`
- `Const pointer needs a name after '*'.`
- `Function Name is already defined with the same parameters.`
- `'Name' is Priv.` / `'Name' is Prot.`
- `Cannot assign to Const 'name'.`
- `Cannot write through Const 'name'.`
- `Cannot call 'Method' on Const 'object'.`
- `Cannot pass Const pointer to mutable 'Name'.`

## Calls and references

- `Unknown function 'Name'.`
- `Function 'Name' requires a namespace, as in Ns::Name.`
- `Namespace access uses '::', as in ehs::Console::Write.`
- `'Name' needs an object.`
- `Static method 'Name' is called as Class::Name().`
- `No matching overload for 'Name'.`
- `No matching constructor for T.`
- `Reference argument must be an lvalue.`
- `Reference initializer must be an lvalue.`
- `Reference return needs an lvalue.`
- `Mv parameters are references. Write 'Mv T &name'.`
- `Multi-value assignment needs a function call on the right.`
- `Return value count does not match the function signature.`
- `No global entry function found. The entry must be declared outside any namespace.`
- `Platform ABI function cannot return multiple values: Name`

## Classes

- `Interface 'T' cannot be constructed.`
- `Class 'T' is abstract.`
- `Cannot call undefined Virt method 'Name'.`
- `Method 'Name' cannot be Virt because the inherited method is not Virt.`
- `= Null is only valid on a Virt method.`
- `Class 'T' can inherit one class; extra parents must be interfaces.`
- `Constructor of 'Derived' must call 'Parent(...)'.`
- `Constructor calls 'Parent' more than once.`
- `Cannot copy T; the class defines a move and no copy.`
- `Cannot copy-assign T; the class defines a move and no copy.`
- `Class 'T' already has a conversion to ...`
- `[] assignment needs a pointer or reference return from operator[].`
- `Pointer arithmetic needs an integer offset. Dereference the pointer to use a class operator.`

## Arrays, heap, control flow

- `Unsized array name needs a brace initializer.`
- `Too many initializers for array name.`
- `Heap array initializer requires a primitive element type.`
- `Heap OperatorNew not found.`
- `Range-for needs an array.`
- `Syscall is only available for --target linux or macos.`
- `Break outside of loop or Switch.`
- `Continue outside of loop.`
- `Duplicate Case value.`
- `Defer cannot take that statement.`
- `Defer cannot nest inside another Defer.`
- `Defer is only valid inside a function.`
- `Defer needs a statement.`
- `IsA: unknown type "T".` / `IsA: unknown pointer "name".`
- `Code generation failed.` / `No machine code produced.`
