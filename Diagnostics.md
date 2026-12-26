# Diagnostics

ArctyxTools reports errors through EHS logs and through direct console messages. A failed compile returns a non-zero process status when the tool can detect the failure.

Language errors include the source file and line, as in `Main.arc:12: Cannot assign to Const 'n'.` The line is the line in that source file.

## Command-line errors

| Message | Cause |
| --- | --- |
| `Missing name after --arch` | `--arch` was given with no name. |
| `Unknown --arch "..."` | The architecture plugin is missing or the name is unknown. |
| `Missing OS after --target` | `--target` was given with no OS. |
| `Unknown --target; use linux, windows, or macos.` | The OS name is not recognized. |
| `Missing path after --heap.` | `--heap` was given with no path. |
| `Missing path after --link.` | `--link` was given with no path. |
| `Missing path after --entry.` | `--entry` was given with no path. |
| `Missing path after -o.` | `-o` or `--output` was given with no path. |
| `Missing input after -o.` | `-o` was given with no source or project file. |
| `Expected a library before the source: ...` | A non-library path appeared before the source when `-o` was used. |
| `Missing source after library inputs.` | Only library paths were given. |
| `Unexpected argument: ...` | An extra path or a flag appeared after the input. Flags belong before the input. |
| `Project file not found: ...` | The `.arctyx` path does not exist. |
| `Could not read project file: ...` | The `.arctyx` file could not be opened. |
| `Project file is missing entry=: ...` | The project file has no `entry` key. |
| `Unknown project target "..."; use linux, windows, or macos.` | `target=` is not a recognized OS. |
| `Unknown project kind "..."; use executable, library, or shared.` | `kind=` is not a recognized output kind. |

## Source selection

| Message | Cause |
| --- | --- |
| `Could not open source "..." for --arch ... --target ...` | No tagged or base file exists. |
| `Source "..." is for x64 but --arch is aarch64.` | A tagged request does not match `--arch`. |
| `Source "..." is for windows but --target is linux.` | A tagged request does not match `--target`. |
| `OS-specific unit "..." is for ... but --target is ...` | A path OS segment does not match `--target`. |

## Directives and heap

| Message | Cause |
| --- | --- |
| `Could not open include "..."` | The `#include` path does not resolve. |
| `Could not open library "..."` | The linked library path does not resolve. |
| `#library was removed; ...` | Source still contains `#library`. Pass the library on the command line or list `library=` in the project file. |
| `Could not read shared library "..."` | The shared library has no readable Arctyx metadata. |
| `Could not open heap unit "..."` | `--heap` or the default `Heap` unit next to `ArctyxTools` cannot be loaded. Relative heap paths resolve from the source file. |
| `Heap OperatorNew not found.` | The heap unit does not define `OperatorNew`. |
| `Heap OperatorDelete not found.` | `Del` cannot find `OperatorDelete`. |
| `Heap OperatorDeleteArray not found.` | `DelArr` cannot find `OperatorDeleteArray`. |

## Language errors

| Message | Cause |
| --- | --- |
| `Pub is not a keyword. ...` | A declaration used `Pub`. |
| `A declaration cannot be both Priv and Prot.` | Both visibility modifiers were written. |
| `Prot is only valid on class or struct members.` | `Prot` appeared at file or namespace scope. |
| `'name' is not valid; the keyword is '...'` | An identifier matched a keyword only by letter case. |
| `'name' is not valid; the primitive is '...'` | A name matched a primitive only by letter case. |
| `'name' is not valid; use 'True'.` | `true`, `false`, `null`, or `This` was written. |
| `'name' is Priv.` / `'name' is Prot.` | Access check failed. |
| `Cannot assign to Const 'name'.` | A const binding was written. |
| `Cannot write through Const 'name'.` | A store used a `Const T *` pointer. |
| `Cannot pass Const pointer to mutable 'Name'.` | A `Const` pointer was passed to a mutable pointer parameter. |
| `Cannot call 'Method' on Const 'name'.` | A `Const` object called a method that is not `Const`. |
| `Constructors cannot be Const.` | A constructor was marked `Const`. |
| `Destructors cannot be Const.` | A destructor was marked `Const`. |
| `Only instance methods can be marked Const.` | `Const` after `()` was written on a free function, `Static` method, or `Extern`. |
| `Virt is only valid on instance methods.` | `Virt` was written on a free function, `Static` method, constructor, or destructor. |
| `= Null is only valid on a Virt method.` | A non-virtual method used `= Null`. |
| `Method 'Name' cannot be Virt because the inherited method is not Virt.` | A derived method marked `Virt` overrides a non-virtual base method. |
| `Cannot call undefined Virt method 'Name'.` | A pure virtual method was called on a type that did not implement it. |
| `Class 'T' is abstract.` | An abstract class was constructed. |
| `Interface 'T' cannot be constructed.` | An interface was constructed. |
| `Class 'T' can inherit one class; extra parents must be interfaces.` | A second class parent was written. |
| `Constructor of 'Dog' must call 'Animal(...)'.` | The parent constructor requires arguments and the derived constructor omitted that call. |
| `Mv parameters are references. Write 'Mv T &name'.` | A move parameter was written as a pointer or value. |
| `Reference argument must be an lvalue.` | A reference parameter received a temporary or a cast. |
| `Reference initializer must be an lvalue.` | A reference local was initialized from a non-lvalue. |
| `Const 'name' needs an initializer.` | A const local was declared without a value. |
| `Const 'name' needs a literal initializer.` | A const global was not given a literal. |
| `No global entry function found. ...` | An executable has no global `Main`. |
| `Syscall is only available for --target linux or macos.` | `Syscall` was used for a Windows target. |
| `Namespace access uses '::', as in ehs::Console::Write.` | A namespace member used `.` for qualification. |
| `Static method 'Method' is called as Class::Method().` | A static method used `.` or `->`. |
| `Function 'Name' requires a namespace, as in Ns::Name.` | A namespaced function was called by the short name from outside that namespace. |
| `Function Name is already defined with the same parameters.` | Two functions or methods share a name and a parameter list. |
| `Template Name is already defined.` | A class or struct template name was defined twice. |
| `Cannot copy T; the class defines a move and no copy.` | A named object was copied from a move-only class. |
| `Cannot copy-assign T; the class defines a move and no copy.` | A named object was copy-assigned from a move-only class. |
| `No matching constructor for T.` | Constructor arguments match no overload, including a default construction with no matching constructor that takes no parameters. |
| `Multi-value assignment needs a function call on the right.` | The right-hand side is not a call. |
| `Multi-value assignment count does not match Name` | Destination count differs from the return count. |
| `Return value count does not match the function signature.` | `Return` count is wrong. |
| `Break outside of loop or Switch.` | `Break` was used outside a loop or `Switch`. |
| `Continue outside of loop.` | `Continue` was used outside a loop. |
| `Switch needs a condition in parentheses.` | The `Switch` header omitted `(...)`. |
| `Switch needs a braced body.` | The `Switch` body was not a block. |
| `Case needs a constant integer, character, or enum value.` | A `Case` value was not a compile-time constant. |
| `Duplicate Case value.` | Two `Case` arms used the same value. |
| `Switch already has a Default.` | A second `Default` was written. |
| `Defer cannot nest inside another Defer.` | A deferred statement contained `Defer`. |
| `Defer cannot take that statement.` | `Defer` was applied to `If`, `While`, `For`, `Switch`, `Return`, `Break`, `Continue`, or another `Defer`. |
| `Range-for needs For (Type name : array).` | The range-for header was malformed. |
| `Range-for needs an array.` | The range-for source was not a stack or heap array. |
| `[] assignment needs a pointer or reference return from operator[].` | `obj[i] = v` used an `operator[]` that does not return a pointer or reference. |
| `Function-pointer initializer must be FnAddr(Func).` | A typed function pointer was initialized from something other than `FnAddr`. |
| `Alias must be written as Alias Name = Template<Args>.` | Alias syntax is wrong. |
| `Alias Name must name a class template instance.` | The alias target is not a class template instantiation. |
| `Alias Name must be declared with the template that owns it.` | A consumer tried to alias a library template. |
| `Alias Name must be declared in the same source as Template.` | The alias and template live in different files. |
| `Conversion operator cannot return Void.` | The destination type is `Void`. |
| `Conversion operators cannot be Static.` | A conversion used `Static`. |
| `Class 'T' already has a conversion to ...` | Two conversions target the same destination. |
| `Cannot convert 'T' to 'U'.` | A class object was used where `U` is required and no matching conversion exists. |

## Linker errors

See [Linker](Linker).

## Reading a failed compile

1. Confirm flags come before the input path. For an `.arctyx` file, confirm `entry=` and that command-line flags override only the values you intend to change.
2. Confirm `--arch` and `--target`. Pass `--heap` to load a heap unit other than the default `Heap` next to `ArctyxTools`.
3. Read the first language or linker error. Language messages start with the source file and line. Later messages are often consequences of that first failure.
4. For include and tag problems, compile the untagged name and let the compiler select the file.
