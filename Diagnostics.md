# Diagnostics

Language errors include the source file and line when that location is known, as in `Main.arc:12: Cannot assign to Const 'n'.` A failed compile returns a non-zero process status when the tool can detect the failure.

## Command line

| Message | Cause |
| --- | --- |
| `Missing name after --arch (e.g. x64, aarch64).` | `--arch` was given with no name |
| `Unknown --arch "...". Loaded architectures:` | The architecture plugin is missing or the name is unknown |
| `Missing OS after --target (linux\|windows\|macos).` | `--target` was given with no OS |
| `Unknown --target; use linux, windows, or macos.` | The OS name is not recognized |
| `Missing path after --heap.` | `--heap` was given with no path |
| `Missing path after --link.` | `--link` was given with no path |
| `Missing path after --entry.` | `--entry` was given with no path |
| `Missing path after -o.` | `-o` or `--output` was given with no path |
| `Missing input after -o.` | `-o` was given with no source or project file |
| `Expected a library before the source: ...` | A non-library path appeared before the source when `-o` was used |
| `Missing source after library inputs.` | Only library paths were given |
| `Unexpected argument: ...` | An extra path or a flag appeared after the input |
| `Project file not found: ...` | The `.arctyx` path does not exist |
| `Could not read project file: ...` | The `.arctyx` file could not be opened |
| `Project file is missing entry=: ...` | The project file has no `entry` key |
| `Unknown project target "..."; use linux, windows, or macos.` | `target=` is not a recognized OS |
| `Unknown project kind "..."; use executable, library, or shared.` | `kind=` is not a recognized output kind |

## Source selection, includes, and heap

| Message | Cause |
| --- | --- |
| `Could not open source "..." for --arch ... --target ...` | No tagged or base file exists |
| `Source "..." is for x64 but --arch is aarch64.` | A tagged request does not match `--arch` |
| `Source "..." is for windows but --target is linux.` | A tagged request does not match `--target` |
| `OS-specific unit "..." is for ... but --target is ...` | A path OS segment does not match `--target` |
| `Could not open include "..."` | The `#include` path does not resolve |
| `Could not open library "..."` | The linked library path does not resolve |
| `#library was removed; pass the library on the command line or list library= in the project file.` | Source still contains `#library` |
| `Could not read shared library "..."` | The shared library has no readable Arctyx metadata |
| `Could not open heap unit "..."` | The heap unit cannot be loaded |
| `Heap OperatorNew not found.` | The heap unit does not define `OperatorNew` |
| `Heap OperatorDelete not found.` | `Del` cannot find `OperatorDelete` |
| `Heap OperatorDeleteArray not found.` | `DelArr` cannot find `OperatorDeleteArray` |
| `Library link failed.` | A linked library could not be loaded |
| `Include processing failed.` | An include or tagged-base fallback failed |

## Names and modifiers

| Message | Cause |
| --- | --- |
| `Pub is not a keyword. Declarations are public unless marked Priv or Prot.` | A declaration used `Pub` |
| `'name' is not valid; the keyword is '...'` | An identifier matched a keyword only by letter case |
| `'name' is not valid; the primitive is '...'` | A name matched a primitive only by letter case |
| `'name' is not valid; use 'True'.` | `true`, `false`, `null`, or `This` was written |
| `A declaration cannot be both Priv and Prot.` | Both visibility modifiers were written |
| `Duplicate Priv modifier.` and the other `Duplicate ... modifier.` messages | The same modifier was written twice |
| `Prot is only valid on class or struct members.` | `Prot` appeared at file or namespace scope |
| `'name' is Priv.` / `'name' is Prot.` | Access check failed |
| `Virt is only valid on instance methods.` | `Virt` was written on a free function, `Static` method, constructor, or destructor |
| `= Null is only valid on a Virt method.` | A non-virtual method used `= Null` |

## Const and pointers

| Message | Cause |
| --- | --- |
| `Cannot assign to Const 'name'.` | A const binding was written |
| `Cannot write through Const 'name'.` | A store used a `Const T *` pointer |
| `Cannot pass Const pointer to mutable 'Name'.` | A `Const` pointer was passed to a mutable pointer parameter |
| `Cannot call 'Method' on Const 'name'.` | A `Const` object called a method that is not `Const` |
| `Const 'name' needs an initializer.` | A const local was declared without a value |
| `Const 'name' needs a literal initializer.` | A const global was not given a literal |
| `Constructors cannot be Const.` / `Destructors cannot be Const.` | A constructor or destructor was marked `Const` |
| `Only instance methods can be marked Const.` | `Const` after `()` was written on a free function, `Static` method, or `Extern` |
| `Const pointer needs a name after '*'.` | `T * Const` was incomplete |

## Calls, classes, and moves

| Message | Cause |
| --- | --- |
| `Function Name is already defined with the same parameters.` | Two functions or methods share a name and a parameter list |
| `No matching overload for 'Name'.` | The call arguments match no overload |
| `Static method 'Method' is called as Class::Method().` | A static method used `.` or `->` |
| `Function 'Name' requires a namespace, as in Ns::Name.` | A namespaced function was called by the short name from outside that namespace |
| `Namespace access uses '::', as in ehs::Console::Write.` | A namespace member used `.` |
| `'Name' needs an object.` | An instance method was called without a receiver |
| `No matching constructor for T.` | Constructor arguments match no overload |
| `Constructor of 'Dog' must call 'Animal(...)'.` | The parent constructor requires arguments |
| `Constructor calls 'Animal' more than once.` | The parent constructor was called twice |
| `Class 'T' is abstract.` | An abstract class was constructed |
| `Interface 'T' cannot be constructed.` | An interface was constructed |
| `Class 'T' can inherit one class; extra parents must be interfaces.` | A second class parent was written |
| `Unknown parent '...'` | A parent name does not resolve |
| `Invalid parent list for 'T'.` | The parent list is malformed |
| `Method 'Name' cannot be Virt because the inherited method is not Virt.` | A derived `Virt` method overrides a non-virtual base method |
| `Cannot call undefined Virt method 'Name'.` | A pure virtual method was called on a type that did not implement it |
| `Mv parameters are references. Write 'Mv T &name'.` | A move parameter was written as a pointer or value |
| `Cannot copy T; the class defines a move and no copy.` | A named object was copied from a move-only class |
| `Cannot copy-assign T; the class defines a move and no copy.` | A named object was copy-assigned from a move-only class |
| `Reference argument must be an lvalue.` | A reference parameter received a temporary or a cast. See [References](References) |
| `Reference initializer must be an lvalue.` | A reference local was initialized from a temporary. See [References](References) |
| `Reference return needs an lvalue.` | A reference return used a temporary. See [References](References) |
| `Class 'T' already has a conversion to ...` | Two conversions target the same destination |
| `Cannot convert 'T' to 'U'.` | A class object was used where `U` is required and no matching conversion exists |
| `Conversion operators cannot be Static.` | A conversion was marked `Static` |
| `Conversion operator cannot return Void.` | A conversion was written with `Void` |
| `Destructor '~T' does not match class 'U'.` | The destructor name does not match the class |
| `Destructor '~T' takes no parameters.` | The destructor listed parameters |
| `Class 'T' already has a destructor.` | A second destructor was declared |
| `Cannot store "Derived" in "Other *".` | A pointer assignment is not a valid upcast |
| `Pointer arithmetic needs an integer offset. Dereference the pointer to use a class operator.` | A class pointer was combined with a class operator |
| `Cannot add two pointers.` | Two pointers were added |
| `Unknown type 'T'.` | A type name does not resolve |

## Control flow and other statements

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
| `Defer cannot take that statement.` | `Defer` was applied to control flow. See [Memory and Heap](Memory-and-Heap#defer) |
| `Defer cannot nest inside another Defer.` | A `Defer` contained another `Defer`. See [Memory and Heap](Memory-and-Heap#defer) |
| `Defer is only valid inside a function.` | `Defer` appeared at file scope. See [Memory and Heap](Memory-and-Heap#defer) |
| `Defer needs a statement.` | `Defer` had no following statement. See [Memory and Heap](Memory-and-Heap#defer) |
| `Range-for needs For (Type name : array).` | The range-for header was malformed |
| `Range-for needs an array.` | The range-for source was not a stack or heap array |
| `[] assignment needs a pointer or reference return from operator[].` | `obj[i] = v` used an `operator[]` that does not return a pointer or reference |
| `Return value count does not match the function signature.` | `Return` count is wrong |
| `Multi-value assignment needs a function call on the right.` | Several destinations were assigned from a non-call |
| `No global entry function found. The entry must be declared outside any namespace.` | An executable has no global `Main` |
| `Syscall is only available for --target linux or macos.` | `Syscall` was used for a Windows target |
| `Alias must be written as Alias Name = Template<Args>.` | Alias syntax is wrong |
| `Alias Name must name a class template instance.` | The alias right-hand side is not a class template instance |
| `Alias Name must be declared with the template that owns it.` | A consumer declared an alias for a library template |
| `Alias Name must be declared in the same source as Template.` | The alias and template live in different files |
| `Alias Name is already defined.` | The alias name collides with an existing alias or template |
| `Template Name has no body.` | A template declaration had no body |
| `Template Name is already defined.` | A class or struct template name was reused |
| `Template argument count does not match Name.` | Instantiation used the wrong number of arguments |
| `Invalid template parameter list for Name.` | The `<...>` list is malformed |
| `Heap array initializer requires a primitive element type.` | A class heap array used a brace initializer |
| `Unsized heap array name needs a brace initializer.` | `New Type[]` was written without `{ ... }` |
| `Unknown function in FnAddr.` | `FnAddr` named a function that does not exist |
| `Function-pointer initializer must be FnAddr(Func).` | A typed function pointer was initialized from something other than `FnAddr` |
| `Unterminated string literal.` | A string was not closed |
| `Unterminated character literal.` | A character literal was not closed |
| `Characters cannot extend to more than one.` | A character literal contained more than one character |
| `Declaration parsing failed.` | A declaration error stopped the compile |
| `Code generation failed.` | A later compile step failed |
| `No machine code produced.` | The compile produced an empty image |

## Linker

See [Linker](Linker).

## Reading a failed compile

1. Confirm flags come before the input path.
2. Confirm `--arch` and `--target`. Pass `--heap` when the heap unit is not next to `ArctyxTools`.
3. Read the first language or linker error. Later messages are often consequences of that first failure.
4. For include and tag problems, compile the untagged name and let the compiler select the file.
