# Storage and Memory
- There are two types of storage - `Stack and Heap`.
- `Stack` has a sequential data arrangement. It stores the value itself and points to the address(long type). Stacks cannot store non quantifiable types. It creates **mini stack** to store non quantifiable values by breaking them down.
- When ran from main it stores in a basic stack. Refernce types cannot be stored in stack. If encountered(like a class or object), it creates a separate stack and stores the value and their reference is stored in the main stack.
- If a value is initialized and changed there may be two cases :
    - The address which the variable has is replaced.
    - New address space created with new value and the variable now points to it.
- C# is called Managed Language meaning that the program runs under the control of the **.NET Common Language Runtime** rather than on the operating system. The CLR manages memory, security, exception handling, garbage collection, thread management and type safety.

---

# Garbage Collection
- `The Garbage Collector (GC)` in .NET is an automatic memory management system that reclaims memory occupied by objects no longer in use. It operates on the managed heap, dividing it into three generations (0, 1, and 2) to optimize memory allocation and collection. The drawback is the time consumed to clear the unused memory. 
- If a value type changes the whole value change, if the reference type changes the values will not change but the reference changes.

--- 

# Microservices
- Services get cloned when a certain limit is reached. For a limit of 1000, if 900 comes it clones to another server.
- A main computer divides the load and gives to other systems. This is called *load balancer*. When requests are low, it shuts down unused systems. 
- **Microservices** breaks the functions to chunks of services to avoid more time for booting. Only required services are scaled. Example: User can be scaled but not authentication. It generally uses *Clean Architecture*.

---

# Single Responsiblity Principle
- A model is the container that defines a structure. It stores only the data.