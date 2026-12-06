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
