# C#
## Introduction
- .NET standard is a open source framework and can run on Windows, Linux and Mac controlled by MIcrosoft. The file extension `.cs` stands for *C Sharp Source*
- Framework works only on Windows
- Current version is .NET 10. It works on all the devices.
- WSA (Windows Subsystem for Android) is a Microsoft feature for Windows 11 that allowed Android apps to run natively on PCs using a virtualized Android environment.
- The general files are tracked by a solution file which is a collection of projects.

## Look into
csv, soc, mvc, json


## Single Responsiblity Principle
- A model is the container that defines a structure. It stores only the data.

## Short Notes
- Top-level statements allow you to write executable code directly at the root of a C# file without wrapping it in a class or a Main method
- Boilerplate refers to standardized, reusable text or code that can be used with minimal modification across multiple contexts.
- Output type is `exe` which is executable file. A Dynamic Link Library (DLL) is a file format used for holding multiple codes and procedures for Windows programs. It packs things for later use.
- `clr` means **Common Language Runtime**. It provides a managed execution environment for code written in multiple .NET languages such as C#, VB.NET, and F#. `JIT` instead odf compiling the whole program immediately it compiles methods only when needed.
- If `Nullable` is enable it will not allow null values for certain objects. To include null, use a question mark `?`
- After building `bin` and `obj` files are created. 
- Value type is **quantified and nullable** (Value-type int, float). Default value for reference type is `null`(Reference type like arrays, class)
- String is basically a **reference type** but virtually taken as a value type.
- **Anti Pattern** is something we should avoid if our code is supposed to be high quality. Ex: Spaghetti Code
- `Single` refers to the single precision of floating point numbers.
- Datatype of variable is a **memory address**.
- C# syntax is similar to C internally it behaves like Java. C# is faster than python because it converts the code to machine code which executes much faster than interpreting bytecode repeatedly. But it is slower than C because in C there is no runtime, no garbage collector or metadata. The CLR adds some overhead in exchange for safety and productivity.
-`internal` can be accessed only within the **same namespace.**

## Basics
- Methods are the building blocks of program.
- When executed compiler converts it to **Intermediate Language**. The clr downloads this and `JIT` converts it to machine readable code.
    ### Storage and Memory
    - There are two types of storage - `Stack and Heap`.
    - `Stack` has a sequential data arrangement. It stores the value itself and points to the address(long type). Stacks cannot store non quantifiable types. It creates **mini stack** to store non quantifiable values by breaking them down.
    - When ran from main it stores in a basic stack. Refernce types cannot be stored in stack. If encountered(like a class or object), it creates a separate stack and stores the value and their reference is stored in the main stack.
    - If a value is initialized and changed there may be two cases :
        - The address which the variable has is replaced.
        - New address space created with new value and the variable now points to it.
    - C# is called Managed Language meaning that the program runs under the control of the **.NET Common Language Runtime** rather than on the operating system. The CLR manages memory, security, exception handling, garbage collection, thread management and type safety.

    ### Garbage Collection
    - `The Garbage Collector (GC)` in .NET is an automatic memory management system that reclaims memory occupied by objects no longer in use. It operates on the managed heap, dividing it into three generations (0, 1, and 2) to optimize memory allocation and collection. The drawback is the time consumed to clear the unused memory. 
- If a value type changes the whole value change, if the reference type changes the values will not change but the reference changes.

## Shortcuts
| Key  |  Description |
|------|---------------|
| fn + f5 | Run and Build |
| Ctrl + Shift + B | Build |
|Rebuild solution | CLean and Build |
|Console.ReadKey() | Wait for the user to enter key |
|Console.ReadLine() | Read an entire line from user (string type) |
|Ctrl+D | Duplicate a line |
|Ctrl+R+R| Rename all the variables |
|f5  | Runs until next breakpoint|
|f10 | Step over |
|f11 | Step into |
|Shift+f9 | Quick watch |
|Ctrl+K+C | Comment out multiple lines |
|Ctril+K+D | Code Formatting |
| ^ | Access numbers from end of array(index from end) |
| . . | Start accessing from the end of array and goes till end(range operator) |
 
## Creating a project
1. Click on new project
2. Go to Console App without framework
3. Give a name and location
4. Solution file and cs file should not be in the same directory
5. Save and Build the file


## Methods and Keywords
### `out` keyword 
- The `out` keyword allows a method to return additional values through parameters. It is a form of **pass by reference**
- If a value is passed as out, its value has to be specified inside the function.

### `TryParse()` method
- int.Parse() may return a runtime error while executing. TryParse() attempts to parse the string to int and if it is not possible it returns the default int value `0`

## Object Oriented Programming
- Object Oriented Programming organizes code into classes and objects which is used for modularity and code reusability. A `class` is the blueprint of the object of the same type.
- The object size isn't always known at the compile time and may outlive the method that created it. So its allocated on the managed heap. The reference itself is typically stored on the stack(when it is local variable).
  ### Inheritance
  - C# does not allow multiple inheritance as it may cause *Diamond Problem*. Consider that there is a Living class which has a method called "move()". Animal and Machine class are inherited from it. RobotDog class inherits from both Animal and Machine class and implements move(). Then it arises a confusion from which class to call the method as they both inherit from Living class.