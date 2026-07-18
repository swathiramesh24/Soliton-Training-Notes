# Storage and Memory
- There are two types of storage - `Stack and Heap`.
- `Stack` has a sequential data arrangement. It stores the value itself and points to the address(long type). Stacks cannot store non quantifiable types. It creates **mini stack** to store non quantifiable values by breaking them down.
- When ran from main it stores in a basic stack. Refernce types cannot be stored in stack. If encountered(like a class or object), it creates a separate stack and stores the value and their reference is stored in the main stack.
- If a value is initialized and changed there may be two cases :
    - The address which the variable has is replaced.
    - New address space created with new value and the variable now points to it.
- C# is called Managed Language meaning that the program runs under the control of the **.NET Common Language Runtime** rather than on the operating system. The CLR manages memory, security, exception handling, garbage collection, thread management and type safety.

## How computer memory works
- Everything in a computer takes a form called binary digits or bits and are stored in memory cells. These are processed by the CPU.
- When there is a task processor takes time to process, retrive or operate on the data. This time taken is called `Memory latency`
- Since the process has to be quick we use memory randomly hence the name `Random Access Memory`. The most common type is *dynamic ram* which consists of transistors and capacitors that charge and discharge.
- But even this is slow for processing so there is a small, high speed internal memory cache called *static ram(fastest memory in computer system)* which consists of six interlocked transistors. 
- There are three permanent storages: *Magnetic storage* where data is stored as magnetic pattern on a film, *Optical based storage* like DVD and Blu-ray uses spinning disks, *Solid State drives* like flash sticks that uses floating gate transistors. 
    ### CPU Cache
    - The CPU cache is the CPU's internal memory. It's job is to store copies of data and instructions of RAM.
    - Cache memory holds duplicates of data from commonly accessed locations in the main memory.
    - Types : L1 Cache ranges from 2KB to 64KB present inside every core of the processor separately. L2 Cache may be inside core or shared between two cores. Size varies from 256KB to 512KB. L3 Cache shared by all cores of the CPU. Used to increase the performance of L1 and L2 cache. Size ranges from 1MB to 8MB.
    - Performance of cache is measured by the number of cache hits to the number of searches. This parameter of measuring performance is known as the Hit Ratio.
    - Cache is much faster than RAM because it uses *SRAM (Static RAM)* instead of DRAM (Dynamic RAM). While DRAM relies on capacitors that constantly drain and need refreshing, SRAM uses transistors that don't need refreshing. 
-When you start a program, the Operating System (OS) creates a "process." It allocates RAM for the program's code, data, and memory stack, assigns a unique Process ID (PID), and schedules the CPU to execute the very first instruction sequentially.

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