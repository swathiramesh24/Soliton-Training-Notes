# C#
## Introduction
- .NET standard is a open source framework and can run on Windows, Linux and Mac controlled by MIcrosoft.
- Framework works only on Windows
- Current version is .NET 10. It works on all the devices.
- WSA (Windows Subsystem for Android) is a Microsoft feature for Windows 11 that allowed Android apps to run natively on PCs using a virtualized Android environment.
- The general files are tracked by a solution file which is a collection of projects.

## Short Notes
- Top-level statements allow you to write executable code directly at the root of a C# file without wrapping it in a class or a Main method
- Boilerplate refers to standardized, reusable text or code that can be used with minimal modification across multiple contexts.
- Output type is `exe` which is executable file. A Dynamic Link Library (DLL) is a file format used for holding multiple codes and procedures for Windows programs. It packs things for later use.
- `clr` means **Common Language Runtime**. It provides a managed execution environment for code written in multiple .NET languages such as C#, VB.NET, and F#.
- If `Nullable` is enable it will not allow null values for certain objects. To include null, use a question mark `?`
- After building `bin` and `obj` files are created. 
- Value type is **quantified and nullable** (Value-type int, float). Default value for reference is `null`(Reference type like arrays, class)
- String is basically a **reference type** but virtually taken as a value type.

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
---

## `out` keyword 
- The `out` keyword allows a method to return additional values through parameters. It is a form of **pass by reference**
- If a value is passed as out, its value has to be specified inside the function.

## TryParse() method
- int.Parse() may return a runtime error while executing. TryParse() attempts to parse the string to int and if it is not possible it returns the default int value `0`