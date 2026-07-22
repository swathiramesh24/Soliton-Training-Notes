# C#
## Introduction
- .NET standard is a open source framework and can run on Windows, Linux and Mac controlled by MIcrosoft. The file extension `.cs` stands for *C Sharp Source*
- Framework works only on Windows
- Current version is .NET 10. It works on all the devices.
- WSA (Windows Subsystem for Android) is a Microsoft feature for Windows 11 that allowed Android apps to run natively on PCs using a virtualized Android environment.
- The general files are tracked by a solution file which is a collection of projects.
 
 ---
 
## Look into
csv, soc, mvc, json
 
 ---
 
# Fudamental Concepts
- `clr` means **Common Language Runtime**. It provides a managed execution environment for code written in multiple .NET languages such as C#, VB.NET, and F#. `JIT` instead odf compiling the whole program immediately it compiles methods only when needed.
- `public` can be accessed anywhere, `private` can be used only in the class that has it, `protected` can be accessed in the same class and the class that inherits it. But it cannot be used outisde the class, like calling the mthod outside.
- CLR is the runtime execution engine responsible for running managed code. `.NET Runtime` is broader. It includes the CLR along with the Base Class Library (BCL), runtime libraries, and other components needed to execute .NET applications.
 
 ---
 
# Short Concepts
## Optional Parameters
- An optional parameter is a method or constructor parameter that has a default value. Internally the method call is rewritten according to the parameters provided. The default value is provided before the method executes and is stored in the stack.
  **Rules**
  1. Optional parameters must come after required parameters.
  2. The default value must be compile time constant.

### Property and Backing field
- A `property` is a class member that provides controlled access to a field. It does not exist as extra storage.
- A `backing field` is the private variable that actually stores the data.
- Only constructor can assign the `readonly` property. `init` allows assignment only during object creation.
 
### Stateful and Stateless classes
 - The `state` if an object is the data stored inside an object at a particular point of time.
 - A `stateful class` stores data that changes over time and its behaviour depends on its current state. They have instance fields, store information, remember previous operations and the objects can have different values.
 - A `stateless class` stores no instance speific data. Its methods depend only on their inputs.
 
 ---

## Short Notes
- Top-level statements allow you to write executable code directly at the root of a C# file without wrapping it in a class or a Main method
- Boilerplate refers to standardized, reusable text or code that can be used with minimal modification across multiple contexts.
- Output type is `exe` which is executable file. A Dynamic Link Library (DLL) is a file format used for holding multiple codes and procedures for Windows programs. It packs things for later use.
- If `Nullable` is enable it will not allow null values for certain objects. To include null, use a question mark `?`
- After building `bin` and `obj` files are created. 
- Value type is **quantified and nullable** (Value-type int, float). Default value for reference type is `null`(Reference type like arrays, class)
- String is basically a **reference type** but virtually taken as a value type.
- **Anti Pattern** is something we should avoid if our code is supposed to be high quality. Ex: Spaghetti Code
- `Single` refers to the single precision of floating point numbers.
- Datatype of variable is a **memory address**.
- C# syntax is similar to C internally it behaves like Java. C# is faster than python because it converts the code to machine code which executes much faster than interpreting bytecode repeatedly. But it is slower than C because in C there is no runtime, no garbage collector or metadata. The CLR adds some overhead in exchange for safety and productivity.
-`internal` can be accessed only within the **same namespace.**
- In explicit conversion of objects if the conversion fails it leads to a runtime error. So the `as` keyword is used. When using as keyword if the conversion fails the value will only be `null`. But it can only be used with types that are nullable.
 
 ---
 
# Shortcuts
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
|Ctrl+K+D | Code Formatting |
| ^ | Access numbers from end of array(index from end) |
| . . | Start accessing from the end of array and goes till end(range operator) |
| ctor + Tab + Tab | Create a constructor automatically | 
| init | Helps set a property during object creation and after that behaves like setter did not exist | 
| using System.Diagnostics | measures how much time a code takes to execute | 
| @name | Lets use reserved keywords as variable, method or class names.Prefixing a string with @ tells the compiler to treat backslashes and newlines literally | 
  
 ---
 
## Creating a project
1. Click on new project
2. Go to Console App without framework
3. Give a name and location
4. Solution file and cs file should not be in the same directory
5. Save and Build the file
 
 ---
 
# Methods
### string.Split()
- string.Split takes a *string and a separator* as parameters. It splits the string into pieces by the separator. The separator can either be a string or a char.
![diagram](images/stringSplit.png)

### string.Join()
- string.Join does the opposite: it takes a collection of strings and joins them with a given separator. Please notice that this method is a static method in the string class. The separator can be a char or a string.
![diagram](images/stringJoin.png)

### Object.ToString()
- It returns a string that represents the current object. It converts an object to its string representation so that it is suitable for display.
- Default implementations of the Object.ToString method return the fully qualified name of the objects type.
![diagram](images/ToString.png)
 
### Extension methods
- Extension methods allow us to seemingly add methods to an existing type without modifying the type's source code.
- Extension methods can only be defined in `static classes`. The extension method should also be static in nature.
- The parameter of the extended type must always be the first parameter, and all the other parameter must be after this.
 ---
 
# Keywords
### `out` keyword 
- The `out` keyword allows a method to return additional values through parameters. It is a form of **pass by reference**
- If a value is passed as out, its value has to be specified inside the function.

### `TryParse()` method
- int.Parse() may return a runtime error while executing. TryParse() attempts to parse the string to int and if it is not possible it returns the default int value `0`

### static keyword
- `static` belongs to the class as whole and not to a specific instance. So it cannot use the instance data like values of fields and other properties.
- static classes can contain only static methods. You can add the static modifier to a local function. A static local function can't capture local variables or instance state.
- While an instance of a class contains a separate copy of all instance fields of the class, there's only one copy of each static field.
- If private methods dont use instance data make then static.`const` values are implicitly(default) static. const values inside a class can be accessed by the class name and not the instance name.
- default access modifier for classes and methods is `private`. If the static feilds are not initialized then they are assigned to their default value. For example : private static DateTime _date; will store the default DateTime (new DateTime(0))
    Date: 01/01/0001 (January 1st, year 1)
    Time: 00:00:00 (midnight)
    Kind: DateTimeKind.Unspecified

    *Use Cases for static in C#*
   - Utility / Helper Methods
   - Constants Shared by All Objects
   - Shared Counters and Global State
   - Singleton Pattern Support
   - Extension Methods
   - Static Constructors
   - Static Classes

- Static classes are `sealed` because they only contain static methods, and *static methods cannot be overridden*. Because the whole point of overriding is to have a specific implementation of a method used when executed on specific instance but static methods are not called on instances. 
 
### nameof expression
- A `nameof` expression produces the name of a variable type or a member as the string constant. It is evaluated at compile time. 

### init keyword
- It follows the principle, I want an object to be configurable when its created but immutable afterward.
`init` allows the property to be assigned only during the object initialization.
- You can also use init in constructor operations and also as backing fields.
- It is cleaner and more flexible than private set. Private set allows values only during constructor or method inside the class. But by using init we can assign values during object initialization but not allowed to modify afterwards.
 
 ---
 
# Object Oriented Programming
- Object Oriented Programming organizes code into classes and objects which is used for modularity and code reusability. A `class` is the blueprint of the object of the same type.
- The object size isn't always known at the compile time and may outlive the method that created it. So its allocated on the managed heap. The reference itself is typically stored on the stack(when it is local variable).
  ### Inheritance
  - C# does not allow multiple inheritance as it may cause *Diamond Problem*. Consider that there is a Living class which has a method called "move()". Animal and Machine class are inherited from it. RobotDog class inherits from both Animal and Machine class and implements move(). Then it arises a confusion from which class to call the method as they both inherit from Living class.
  ### Polymorphism
  - Polymorphism is the provision of single interface to entities of different types.
  ### Abstraction
  - Designing software around behaviour (what an object does) instead of implementation (how it does it).
  - This follows the *Dependency Inversion Principle* which states that high level modules should not depend on low level modules.
  - Choose an abstract class when multiple related classes share state and common implementation that you want to reuse. Choose an interface when you want to define a capability or contract that unrelated classes can implement.
  - Interface is a *CAN DO* relationship while Abstraction is *IS A* relationship.
- When we use {get; set;} it automatically creates a hidden backing field.
- Constructor overloading cannot be done by overload of return type. `this` means calling constructor in the same class, while `base` means calling a constructor in the parent class.

  | Abstract Class                 | Interface                                                                         |
| ------------------------------ | --------------------------------------------------------------------------------- |
| Can have implementation        | No instance state; can define contracts and (modern C#) default interface methods |
| Can have fields                | Cannot have instance fields                                                       |
| Constructors allowed           | No constructors for object creation                                               |
| Single inheritance             | Multiple interfaces can be implemented                                            |
| Represents "is-a" relationship | Represents a capability/contract ("can-do")                                       |
 
 ---
 
# Interfaces
- Interfaces are used to define a base type for types exposing methods with the same signature. A method that implements the interface must be `public` and should be overrriden as they are implicitly `virtual`
- It creates a `behave like` relationship between types
- In abstraction, multiple classes share the same common behaviour but also needs their own implementation.
- Interfaces define a contract that classes must implement, the classes may be unrelated but they need the same capability.
- It cannot have a different parameter or a return type from the interface method.
- When an interface is inherited from another interface, there is no need to override or implement the method in that interface but should be implemented in the class that inherits it. 

## Q&A
**1. Comparing constructor and object initializer**
**Ans:** 
Constructor
Purpose: Ensures required initialization logic runs when an object is created.
When to use:
You need to enforce mandatory parameters.
You have complex initialization logic (e.g., validation, calculations).
You want to prevent partially initialized objects.

Object Initializer
Purpose: Quickly set properties/fields after calling a constructor (usually the parameterless one).
When to use:
You want concise syntax for setting multiple properties.
You don’t need complex validation in the constructor.
You’re working with data transfer objects (DTOs) or models with public setters.

*Note:* Use constructors when you need required parameters or logic during creation. Use object initializers for simple, flexible assignments — especially for DTOs, configuration objects, or test data.

**2. Consider that there is a parent class and a child class is derived from it. If they both consists of constructor, which will be called?**
**Ans:**
Both the constructors will be called first base and then the child class constructor.