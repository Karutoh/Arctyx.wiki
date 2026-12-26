# Diagnostics

Language errors include the source file and line when that location is known, as in `Main.arc:12: Cannot assign to Const 'n'.` A failed compile returns a non-zero process status when the tool can detect the failure.

Command-line errors are listed on [Compiler Usage](Compiler-Usage). Linker errors are listed on [Linker](Linker).

## Source form and names

| Message | Cause |
| --- | --- |
| `Unterminated string literal.` | A string omitted the closing quote |
| `Unterminated character literal.` | A character omitted the closing quote |
| `Characters cannot extend to more than one.` | A character literal held more than one character |
| `'name' is not valid; the keyword is 'Keyword'.` | A reserved keyword was written in the wrong case |
| `'name' is not valid; the primitive is 'Type'.` | A primitive name was written in the wrong case |
| `'name' is not valid; use 'True'.` | `True`, `False`, `Null`, or `this` was written in the wrong case |
| `Pub is not a keyword. Declarations are public unless marked Priv or Prot.` | `Pub` was written |
| `#library was removed; pass the library on the command line or list library= in the project file.` | A `#library` directive was used |
| `Invalid #include.` | The include path was not quoted |
| `Unterminated #include path.` | The include path omitted the closing quote |
| `Could not open include "...".` | The included file was missing |
| `Include processing failed.` | Include expansion failed |

## Declarations and types

| Message | Cause |
| --- | --- |
| `Unknown type 'T'.` | A type name does not resolve |
| `Duplicate Priv modifier.` / `Duplicate Prot modifier.` / `Duplicate Static modifier.` / `Duplicate Const modifier.` / `Duplicate Virt modifier.` | The same modifier was written twice |
| `A declaration cannot be both Priv and Prot.` | Both visibility modifiers were written |
| `Prot is only valid on class or struct members.` | `Prot` was used outside a class or struct |
| `Virt is only valid on instance methods.` | `Virt` was used on a non-method or a static method |
| `Only instance methods can be marked Const.` | A constructor, destructor, static method, or `Extern` was marked `Const` |
| `Const 'name' needs an initializer.` | A `Const` local or pointer binding had no initializer |
| `Const 'name' needs a literal initializer.` | A file-scope `Const` had no literal initializer |
| `Const pointer needs a name after '*'.` | `T * Const` omitted the name |
| `Function Name is already defined with the same parameters.` | A duplicate signature was declared |
| `Declaration parsing failed.` | A declaration could not be parsed |

## Visibility and Const

| Message | Cause |
| --- | --- |
| `'Name' is Priv.` | A private symbol was used from outside its owner |
| `'Name' is Prot.` | A protected symbol was used from outside the class and its derived classes |
| `Cannot assign to Const 'name'.` | A `Const` binding was assigned |
| `Cannot write through Const 'name'.` | A store went through `Const T *` |
| `Cannot call 'Method' on Const 'object'.` | A non-const method was called on a `Const` object |
| `Cannot pass Const pointer to mutable 'Name'.` | A `Const T *` was passed to a `T *` parameter |

## Functions and calls

| Message | Cause |
| --- | --- |
| `Unknown function 'Name'.` | The call name does not resolve |
| `Function 'Name' requires a namespace, as in Ns::Name.` | A namespaced function was called by its short name |
| `Namespace access uses '::', as in ehs::Console::Write.` | A namespace member was accessed with `.` |
| `'Name' needs an object.` | An instance method was called without a receiver |
| `Static method 'Name' is called as Class::Name().` | A static method was called with `.` |
| `No matching overload for 'Name'.` | No overload matched the arguments |
| `No matching constructor for T.` | No constructor matched the arguments |
| `Reference argument must be an lvalue.` | A reference parameter received a temporary or a cast. See [References](References) |
| `Reference initializer must be an lvalue.` | A reference local was initialized from a temporary. See [References](References) |
| `Reference return needs an lvalue.` | A reference return used a temporary. See [References](References) |
| `Mv parameters are references. Write 'Mv T &name'.` | A move parameter was written as a pointer or value |
| `Multi-value assignment needs a function call on the right.` | Several destinations were assigned from a non-call |
| `Multi-value assignment count does not match Name` | Destination count differed from the return count |
| `Return value count does not match the function signature.` | `Return` count is wrong |
| `Multiple return values used in a single-return function.` | `Return a, b` was used in a single-return function |
| `No global entry function found. The entry must be declared outside any namespace.` | `Main` was missing or nested |
| `Unknown function pointer 'name'.` | A call used a name that is not a function pointer |
| `Invalid function-pointer declaration.` | A typed function pointer declaration was malformed |
| `Function-pointer initializer must be FnAddr(Func).` | A function pointer was initialized from something other than `FnAddr` |
| `Unknown function in FnAddr.` | `FnAddr` named an unknown function |
| `Platform ABI function cannot return multiple values: Name` | `Extern` or `Main` returned several values |

## Classes and inheritance

| Message | Cause |
| --- | --- |
| `Interface 'T' cannot be constructed.` | An interface was constructed or allocated |
| `Class 'T' is abstract.` | An abstract class was constructed or allocated |
| `Cannot call undefined Virt method 'Name'.` | A pure virtual method was called on a type that did not implement it |
| `Method 'Name' cannot be Virt because the inherited method is not Virt.` | A derived `Virt` method overrides a non-virtual base method |
| `= Null is only valid on a Virt method.` | `= Null` was written on a non-virtual method |
| `Invalid parent list for 'T'.` | The parent list is malformed |
| `Unknown parent 'Name'.` | A parent name does not resolve |
| `Class 'T' can inherit one class; extra parents must be interfaces.` | A second class parent was written |
| `Constructor of 'Derived' must call 'Parent(...)'.` | The parent requires constructor arguments |
| `Constructor calls 'Parent' more than once.` | The parent constructor was called twice |
| `Constructors cannot be Const.` | A constructor was marked `Const` |
| `Destructors cannot be Const.` | A destructor was marked `Const` |
| `Destructor '~T' takes no parameters.` | A destructor listed parameters |
| `Destructor '~Name' does not match class 'U'.` | The destructor name does not match the class |
| `Class 'T' already has a destructor.` | A second destructor was declared |
| `Cannot store "Derived" in "Other *".` | A pointer assignment is not a valid upcast |
| `Cannot copy T; the class defines a move and no copy.` | A named object was copied from a move-only class |
| `Cannot copy-assign T; the class defines a move and no copy.` | A named object was copy-assigned from a move-only class |
| `Class 'T' already has a conversion to ...` | Two conversions target the same destination |
| `Cannot convert 'T' to 'U'.` | A class object was used where `U` is required and no matching conversion exists |
| `Conversion operators cannot be Static.` | A conversion was marked `Static` |
| `Conversion operator cannot return Void.` | A conversion was written with `Void` |
| `Class 'T' has no + operator.` | An overloadable operator was used and the class does not define it |
| `[] assignment needs a pointer or reference return from operator[].` | `obj[i] = v` used an `operator[]` that does not return a pointer or reference |
| `Pointer arithmetic needs an integer offset. Dereference the pointer to use a class operator.` | A class pointer was combined with a class operator |
| `Cannot add two pointers.` | Two pointers were added |
| `Cannot subtract a pointer from a non-pointer.` | A pointer was subtracted from a non-pointer |
| `Cannot dereference 'name'; ...` | `*` was applied to a non-pointer |

## Arrays, heap, and builtins

| Message | Cause |
| --- | --- |
| `Unsized array name needs a brace initializer.` | `T name[]` omitted `{ ... }` |
| `Too many initializers for array name.` | A brace list was longer than the array |
| `Invalid array initializer for name.` | The brace list was malformed |
| `Unsized heap array name needs a brace initializer.` | `New T[]` omitted the brace list |
| `Heap array initializer requires a primitive element type.` | A class heap array used a brace initializer |
| `Heap initializer requires a primitive element type.` | `New Type(value)` used a non-primitive type |
| `Invalid heap array size for New T.` | The heap array size was malformed |
| `Unsupported New expression for T.` | The `New` form is not recognized |
| `Heap OperatorNew not found.` | The heap unit is missing `OperatorNew` |
| `Heap OperatorDelete not found.` | The heap unit is missing `OperatorDelete` |
| `Heap OperatorDeleteArray not found.` | The heap unit is missing `OperatorDeleteArray` |
| `Unknown pointer in Del/DelArr: name` | `Del` or `DelArr` named an unknown pointer |
| `Del/DelArr needs a pointer: name` | `Del` or `DelArr` named a non-pointer member |
| `IsA: unknown type "T".` | `IsA` named an unknown type |
| `IsA: unknown pointer "name".` | `IsA` named an unknown pointer |
| `Range-for needs For (Type name : array).` | The range-for header was malformed |
| `Range-for needs an array.` | The range-for source was not a stack or heap array |
| `Syscall is only available for --target linux or macos.` | `Syscall` was used for Windows |

## Control flow

| Message | Cause |
| --- | --- |
| `Break outside of loop or Switch.` | `Break` was used outside a loop or `Switch` |
| `Continue outside of loop.` | `Continue` was used outside a loop |
| `Switch needs a condition in parentheses.` | The `Switch` header omitted `(...)` |
| `Switch needs a braced body.` | The `Switch` body was not braced |
| `Switch statements must follow a Case or Default.` | A statement appeared before any arm |
| `Case needs a constant integer, character, or enum value.` | A `Case` value was not a compile-time constant |
| `Duplicate Case value.` | Two `Case` arms used the same value |
| `Default does not take a value.` | `Default` was given a value |
| `Switch already has a Default.` | Two `Default` arms were written |
| `Case is only valid in a Switch body.` | `Case` or `Default` appeared outside `Switch` |
| `Defer cannot take that statement.` | `Defer` was applied to control flow. See [Memory and Heap](Memory-and-Heap#defer) |
| `Defer cannot nest inside another Defer.` | A `Defer` contained another `Defer` |
| `Defer is only valid inside a function.` | `Defer` appeared at file scope |
| `Defer needs a statement.` | `Defer` had no following statement |
| `Failed to compile statement in Name.` | A statement in that function failed |
| `Function body failed to compile: Name` | The function body failed |
| `Code generation failed.` | Code generation failed after declarations |
| `No machine code produced.` | The compile produced an empty image |

## Reading a failed compile

1. Confirm flags come before the input path.
2. Confirm `--arch` and `--target`. Pass `--heap` when the heap unit is not next to `ArctyxTools`.
3. Read the first language or linker error. Later messages are often consequences of that first failure.
4. For include and tag problems, compile the untagged name and let the compiler select the file.
