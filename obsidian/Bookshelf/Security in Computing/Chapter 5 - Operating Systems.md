### Security in Operating Systems

The operating system is the fundamental controller of all system resources - which makes it a primary target of attack as well. When the operating system initializes at system boot time, it initiates tasks in an orderly sequence: 
1. ***primitive functions and device drivers*** 
2. ***process controllers*** 
3. ***file and memory management routines*** 
4. ***finally the user interface.***

**rootkit** : a class of malware that **embeds itself directly into the operating system** to operate with root privileges, making it undetectable and unstoppable.

### Protected Objects
The rise of multiprogramming meant that several aspects of a computing system required protection:
- memory
- sharable I/O devices, such as disks
- serially reusable I/O devices, such as printers and tape drives
- sharable programs and subprocedures
- networks
- sharable data

the functions are grouped in three categories:
1. security kernel (to enforce security)
2. operating system kernel (to allocate primitive resources such as time or access to hardware devices)
3. other operating system functions (to implement the user’s interface to hardware)

| Layer (top to bottom)                  | Operating System | Operating System Kernel | Security Kernel |
| -------------------------------------- | :--------------: | :---------------------: | :-------------: |
| Subprocesses of User Processes         |        —         |            —            |        —        |
| User Processes                         |        —         |            —            |        —        |
| Compilers, Database Managers           |        —         |            —            |        —        |
| Utility Functions                      |        ✓         |            —            |        —        |
| File Systems, Device Allocation        |        ✓         |            —            |        —        |
| Scheduling, Sharing, Memory Management |        ✓         |            —            |        —        |
| Synchronization, Allocation            |        ✓         |            ✓            |        —        |
| Security Functions                     |        ✓         |            ✓            |        ✓        |
| Hardware                               |        ✓         |            ✓            |        ✓        |
Example of Authentication Functions Spanning Layers in an Operating System

![[Auth Functions Spanning Layers.png|472]]


The operating system must protect itself in order to protect its users and resources.

### Operating System Tools to Implement Security Functions

##### Audit log
One important operating system function related to the access control function is audit: a log of which subject accessed which object when and in what manner. Auditing is a tool for reacting after a security breach, not for preventing one. If critical information is leaked, an audit log may help to determine exactly what information has been compromised and perhaps by whom and when.

##### Virtualization
Another important operating system security technique is virtualization, providing the appearance of one set of resources by using different resources.
The operating system presents each user with just the resources that class of user should see. 
###### Hypervisor
A **hypervisor**, or **virtual machine monitor**, is the software that implements a virtual machine. It receives all user access requests, directly passes along those that apply to real resources the user is allowed to access, and redirects other requests to the virtualized resources.
###### Sandbox
A concept similar to virtualization is that of a sandbox. As its name implies, a **sandbox** is a protected environment in which a program can run and not endanger anything else on the system.
###### Honeypot
System to lure an attacker into an environment that can be both controlled and monitored

##### Separation and Sharing
The basis of protection is separation: keeping each user’s objects separate from all other users. Types of separations:
1. **_physical separation_** : different processes use different physical objects
2. **_temporal separation_** : processes having different security requirements are executed at different times
3. **_logical separation_** : users operate under the illusion that no other processes exist, as when an operating system constrains a program’s accesses so that the program cannot access objects outside its permitted domain
4. **_cryptographic separation_** : by which processes conceal their data and computations in such a way that they are unintelligible to outside processes

We generally want to separate one user from another user’s objects, but we also want to be able to provide sharing for some of those objects. For example, two users with two bodies of sensitive data may want to invoke the same search algorithm or function call. We would like the users to be able to share the algorithms and functions without compromising their individual data.

operating system can support separation and sharing in several ways: 
1. **_Do not protect_** : Operating systems with no protection are appropriate when sensitive procedures are being run at separate times.
2. **_Isolate_** : When an operating system provides isolation, different processes running concurrently are unaware of the presence of each other. Each process has its own address space, files, and other objects.
3. **_Share all or share nothing_** : With this form of protection, the owner of an object declares it to be public or private.
4. **_Share but limit access_** 
5. **_Limit use of an object_** : This form of protection limits not just the access to an object but the use made of that object after it has been accessed.

##### Hardware Protection of Memory
we describe several ways of protecting a memory space. We want a program to share selected parts of memory with other programs and even other users, and especially we want the operating system and a user to coexist in memory without the user’s being able to interfere with the operating system.
1. ***Fence*** : a **fence** is a method to confine users to one side of a boundary. One implementation used a hardware register, often called a fence register, containing the address of the end of the operating system.![[fence.png|511]]
2. ***Base/Bounds Registers*** : A variable fence register is generally known as a **base register**. ![[base-and-bound-registors.png|524]]
   This technique protects a program’s addresses from modification by another user. When execution changes from one user’s program to another’s, the operating system must change the contents of the base and bounds registers to reflect the true address space for that user.
   This change is part of the general preparation, called a ***context switch***, that the operating system must perform when transferring control from one user to another.
3. ***Tagged Architecture*** : Base/bounds registers protect one contiguous memory range at a time, making it hard to give different fields different permissions or make selected values read-only after initialization. They also make it hard to share different, overlapping sets of data with different modules without copying or rearranging the data.
   An alternative is **tagged architecture** where every portion of machine memory has extra bit/bits to identify access right to that word. One memory location may be protected as execute-only (for example, the object code of instructions), whereas another is protected for fetch-only (for example, read) data access, and another accessible for modification (for example, write).

##### Virtual Memory
Two more approaches to memory protection, each of which can be implemented on top of a conventional machine structure:
1. ***Segmentation*** : Segmentation divides a program into logical units, such as a procedure, an array, or a module’s local data. Each segment has its own base address, bounds, and access permissions. This gives the effect of many base-and-bounds register pairs.
   A code or data item within a segment is addressed as the pair _〈name_, _offset〉_, where _name_ is the name of the segment containing the data item and _offset_ is its location within the segment ![[segmentation.png|444]]
   The operating system typically maintains a segment table for each process. To translate an address *〈name, offset〉*, the hardware looks up the segment’s base address and adds the offset. Processes share a segment when their table entries point to the same location in memory. Thus, a user’s program does not know what true memory addresses it uses. It has no way—and no need—to determine the actual address associated with a particular 〈name, offset〉. The〈name, offset〉 pair is adequate to access any data or instruction to which a program should have access.
   ![[segment_address_translation.png|488]]
   This hiding of addresses has three advantages for the operating system.
	   1. The operating system can place any segment at any location or move any segment to any location, even after the program begins to execute.
	   2. A segment can be removed from main memory (and stored on an auxiliary device) if it is not being used currently. (These first two advantages explain why this technique is called virtual memory
	   3. Every address reference passes through the operating system, so there is an opportunity to check each one for protection.

   The security benefits of segmentation: 
	   1. Each address reference is checked—strictly within the size of the segment—for protection.
	   2. Many different classes of data items can be assigned different levels of protection.
	   3. Two or more users can share access to a segment, with potentially different access rights.
	   4. A user cannot generate an address or access to an unpermitted segment.

2. ***Paging*** : An alternative to segmentation is paging. The program is divided into equal-sized pieces called pages, and memory is divided into equal-sized units called page frames. (For implementation reasons, the page size is usually chosen to be a power of 2 between 512 and 4096 bytes.) As with segmentation, each address in a paging scheme is a two-part object, this time consisting of 〈 page, offset〉. Each address is again translated by a process similar to that of segmentation: The operating system maintains a table of user page numbers and their true addresses in memory. The page portion of every 〈 page, offset〉 reference is converted to a page frame address by a table lookup; the offset portion is added to the page frame address to produce the real memory address of the object referred to as 〈 page, offset〉.
   ![[page_address_translation.png|431]]
   Paging allows the security advantages of segmentation with more efficient memory management.
   

### Security in the Design of Operating Systems
#### Layered Design

As described previously, a nontrivial operating system consists of at least four levels: hardware, kernel, executive, and user. Each of these layers can include sublayers. The user level may also have quasi-system programs, such as database managers or graphical user interface shells, that constitute separate layers of security themselves.

#### Layered Trust

A secure operating system can be organized as concentric layers. The innermost layers handle the most sensitive operations, and processes closer to the center are more trusted and have greater access. To enforce logical separation, the inner layers mediate access by outer layers.

In Peter Neumann’s Provably Secure Operating System (PSOS), each layer encapsulates the layers beneath it and exposes services to the layers above. Removing an outer layer leaves a coherent system with fewer capabilities.

#### Kernelized Design

The **kernel**, also called the **nucleus** or **core**, handles an operating system’s lowest-level functions, including synchronization, interprocess communication, and interrupt handling. 
The **security kernel** enforces security across the operating system and provides security interfaces between the hardware, the OS, and other system components. It typically resides within the OS kernel. Security kernel: locus of all security enforcement.
There are several good design reasons why security functions may be isolated in a security kernel. 
- **Coverage** - The security kernel checks every access to a protected object.
- **Separation** - Isolating security mechanisms from the rest of the OS and from user space helps protect them from tampering.
- **Unity** - Centralizing security functions makes faults easier to trace.
- **Modifiability** - Localized changes are easier to make and test, and their effects on interfaces are easier to track.
- **Compactness** - Limiting the kernel to security functions keeps it small.
- **Verifiability** - A small kernel is easier to analyze rigorously. Formal methods can check that its states and transitions preserve security.

##### Reference Monitor
The most important part of a security Kernel is _reference monitor_, the portion that controls accesses to objects. The reference monitor mediates every access by a subject to an object, allowing only what the security policy permits.
Its checks can be distributed across the code that controls access to files, devices, memory, and interprocess communication. Together, these checks form a boundary that every access must cross.
A _reference monitor_ must be : 
- _tamperproof_, that is, impossible to weaken or disable
- _unbypassable_, that is, always invoked when access to any object is required
- _analyzable_, that is, small enough to be subjected to analysis and testing, the completeness of which can be ensured

#### Secure Design Principles

- least privilege
- economy of mechanism
- open design
- complete mediation
- permission based
- separation of privilege
- least common mechanism
- ease of use

#### Trusted Systems
A **trusted system** has evidence that it enforces a defined security policy. The degree of trust depends on the data, the operating environment, and the strength of that evidence. A trusted operating system, for example, can limit what untrusted code can access and let users perform approved operations without giving them direct access to sensitive data.

A trusted system needs three things.

- **A defined policy** that specifies what the system must protect and which operations it allows.
- **Adequate mechanisms** to enforce that policy.
- **Independent evaluation** to verify that those mechanisms are appropriate, correctly implemented, and effective.

For **trusted software**, rigorous analysis and testing assess four properties.

- **Functional correctness** - The software behaves as specified.
- **Integrity** - Invalid or unauthorized requests leave data intact.
- **Limited privilege** - The software uses only the access it needs and keeps sensitive data and permissions from untrusted callers.
- **Appropriate assurance** - The depth of evaluation matches the sensitivity of the data and the risks of the environment.

A **trusted process** can violate security policy if it runs incorrectly. A **trusted product** has been evaluated and approved. The **trusted computing base (TCB)** is the full set of hardware, firmware, and software mechanisms that together enforce the system’s security policy.

##### Trusted Computing Base (TCB)
Trusted computing base (TCB): everything necessary for a system to enforce its security policy.
A correctly implemented **trusted computing base (TCB)** protects itself and enforces the system’s security policy even if every component outside it is malicious.
The **trusted computing base (TCB)** includes the components the system relies on to enforce its security policy.
- **Hardware** - Processors, memory, registers, clocks, and I/O devices.
- **Process isolation** - Mechanisms that separate and protect security-critical processes.
- **Security files** - The access control database and records used for identification and authentication.
- **Protected memory** - Memory safeguards that prevent tampering with the reference monitor.
- **Interprocess communication** - Mechanisms that let TCB components exchange data and invoke one another securely. For example, the reference monitor can pass event data to the audit routine.
  
  ![[tcb vs nontcb.png|528]]
  The **trusted computing base (TCB)** protects each domain’s confidentiality and integrity by monitoring four kinds of operations.

- **Process activation** — Protects security-sensitive state during context switches, including registers, memory mappings, and file access permissions.
- **Execution domain switching** — Controls calls across domains and access to the data and services they provide.
- **Memory protection** — Checks memory accesses to protect each domain’s code and data from unauthorized reads and writes.
- **I/O operations** — Mediates transfers that can cross multiple domains, from user programs to hardware devices.