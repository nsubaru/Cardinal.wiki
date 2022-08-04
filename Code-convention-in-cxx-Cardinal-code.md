File name **must** represent the namespace where the main is in file.

Any **Component** should use next structure:
- **[Component].Base.h** - includes **all required** by this component references;
- **[Component].[Name].[h/cpp]** - one or more code files with implementation;
- **[Component].h** file - public component include file.

**Note:** _in some specific cases the component structure can be different. 
For example: Base can be a folder with its own structure, in this case you will have [Component].**Base.Base**.h file and it's ok._

----
Namespace should be the same as full file name **without **extensions, use dot as a namespace level separator.

Note: _in some cases this rule **can be ignored** if you define a template specialization or a function from another component, which is **private** and should be acсessible **only** from target and original namespaces. Also it is allowed to use the previous level namespace if it is a **subcomponent or folder**, created only for logical separating of some group of files._

---
When the component requires a special initializing and located in **Core API**, it is **needed** to define methods with component name in **Rem.Core.Init.h** and **Rem.Core.Stop.h**, and insert a call into **Rem.Core.Stage1.cpp** or **Rem.Core.Stage2.cpp**. If the component is implemented as **DI Service**, don't forget to register it in **IOC** container or define as **BootUp** service.

----
If you are planning to use the **NT API**, include of **Rem.Core.Base.NTAPI.h** **must be last** in the include list and only in **cpp** file. This include **should not** use in any include file except the internal includes. 
**IMPORTANT:** This include **must be** included last in file.

----
For class name and function\method name use **PascalCasing**.
Example: 
```c++
class RefCountT { ... } 
```
----
For private class value, function\method argument and local variable use **camelCasing**. 
Exception is only for **low level C code** which is used in default **NT OS driver style**.

Example Cxx code:
```c++
class RefCountT {
private:
    SizeT value:

public:
    ...
    void SetValue(SizeT newValue) const {
        this->value = newValue;
    }
    ...
}
```
The example of low level C code:
``` C
HANDLE hFile;
NTSTATUS status;
status = NtCreateFile(hFile, ...);
```
----
For templates argument add **T** or **U** (if **T** exists in same scope) before argument name. Or use T, U as a default template argument name:
``` C++
template<typename TLambda, typename ... TArgs>
bool IsInvockable = Invockable<TLambda, TArgs...>::Value;

template<typename T, typename U>
bool IsSame = IsSame<T, U>::Value;
```
For public class variable use **Property** with **Getter** or **Getter and Setter**:
```c++
class RefCountT {
private:
    SizeT value:

public:
    ...
    void SetValue(SizeT newValue) onst {
        this->value = newValue;
    }
    
    SizeT GetValue() const {
        return this->value;
    }

    SizeT Property(GetValue, SetValue) Value;
    ...
}
```
----
Separation logic and ordering for methods in classes:
1. Public inner types and type aliases;
1. Private types and type aliases;
1. Private variables;
1. Protected variables;
1. Protected methods;
1. Ctors;
1. Public methods;
1. Private methods;
1. Dtor.

Note: _public and private methods can be mixed for sake of separation logic if it needed._

----
For classes, prefer using **RefCountClass** macros, than implement reference counting manually.
Also for small methods use **ForceInline** directive to force MSVC compiler to make method inline.

----

There are some built-in constructions, which should be used in some situations:
- **Unsafe** - for marking expression, which is internal API or a deprecated call;
- **DeprecatedCall** - for marking method as deprecated by some specific reason;
- **InternalApiCall** - for marking method as which **should not be used in high level code**;
- **Property** - for defining class/struct property using access method, which can **only** be **get** or **get and set**;
- **UnusedData** - for notifying compiler, that the value/argument may be unused. **For example:** in some branches or some instantiations of function/method/class;
- **NoDiscard** - for notifying compiler, that the result of method/function **should** be used;
- **StructOffsetOfMember** - return field offset in struct;
- **InlineLambda** - force inline lambda in the invocation place (if invocation is executed by the pointer to function, than it will not work);
- **ForceInline** - force inline function/method (if invocation is executed by the pointer to function/method, than it will not work);
- **Restrict** - informs the compiler, that the pointer variable stores the unique address, which **will be used** only via this variable (ignoring rule make UB);
- **ArrowFunct** - makes small lambda on place (max 12 arguments), example:
```cpp
ArrowFunct(x, x + 1); 
[](auto x) { return x + 1; }
```
- **ArrowFunctWithClosure** - makes small lambda with capturing all variables by ref on place (max 12 arguments), example:
```cpp
ArrowFunctWithClosure(x, x + 1); 
[&](auto x) { return x + 1; }
```
- **SourcePosition** - returns the **File and Line**, in which they use:
  - File returns as a const array of **Chars**;
  - Line as a number.