## The Security Environment
### Slide 1 : Security
Imagine a very common scenario, a process is asking the OS to open a file. Before the OS hands over it's content, what does it needs to know ?
Maybe which process is asking, the user access level who invoked the process, the operation it wants to perform, and there are many. In short the OS just cannot hand over the contents without any security check. 
### Slide 2 : Security (Roadmap Slide)
We’ll start by deciding what we want to protect and what could go wrong. Then we’ll look at how the OS enforces access rules. Later, we’ll see how cryptography and authentication support those rules, and how programming bugs can undermine them.
### Slide 3 : Computer Security
Computer security covers a lot of ground. Network security looks at what happens to data in transit. Digital forensics tries to reconstruct what happened after an incident. Today we’re looking at the operating system. When several programs run on the same machine, what stops one program from reading another program’s memory or opening files it shouldn’t have access to?
### Slide 4 : Threat Modeling
Suppose you install a photo-editing app and give it one picture to crop. Should it be able to see the rest of your camera roll? That’s a threat-modeling question. **What are we protecting?** The other photos on your phone. **Who are we protecting them from, and what can they do?** The app runs code on your phone, and what it can read depends on the access the operating system gives it. For this task, the OS can grant access to the picture you selected.
### Slide 5 : Three steps in Threat Modeling
- ***System Understanding*** - Understand the system and follow the data
- ***Threat Categorization*** - Name what could go wrong
- ***Mitigation*** - Chose a control that addresses the threat
### Slide 6 : System Understanding
To properly protect a system, you need to understand it. Let's take the example of a college library system. 
- Start with identifying the assets. In our case let's say it is catalog records and borrowing history.
- Then identify the actors - such as visitors and librarians. and the **entry points** they use to access the library system
- Finally, mark the **trust or privilege boundaries**.
### Slide 7 : College Library System Diagram
Let’s trace a catalog search. A visitor sends a request to the web server. The application queries the database, gets a result, and sends a response to the visitor. Now trace a librarian’s update along the same path. Both requests reach the server, but the update changes persistent data. That difference tells us where to look for an authorization check.
### Slide 8 : Threat Categorization (STRIDE)
- Look at the system from an attacker's **POV**, their goals and how they may achieve it.
- We get introduced to the concept of **STRIDE**. 
	- **Spoofing (S)** - Someone impersonates a librarian.
	- **Tampering (T)** - Someone changes a catalog record without permission.
	- **Repudiation (R)** - Someone denies making a change, and the site lacks a reliable audit record.
	- **Information Disclosure (I)** - Someone sees another student’s borrowing history.
	- **Denial of service (D)** - Students can’t search the catalog when they need it.
	- **Elevation of privilege (E)** - A regular account gains librarian permissions.
### Slide 9 : Mitigation
Take the specific threat you identified and choose a control that addresses it. 
- If someone repeatedly guesses a password through the login page, rate limiting reduces how many guesses they can try. 
- If someone can observe network traffic, encryption in transit protects the contents. 
- If a visitor tries to edit a catalog record, the server checks whether that account has permission to make the change.
### Slide 10 : Operating Systems Security
In our course we will only discuss about OS

### Slide 11 : Computer Security (CIA Triad)
When we say we want to protect something, what property do we care about the most.
	- **Confidentiality (C)** - who can see it
	- **Integrity (I)** - who can change it and whether it stays correct
	- **Availability (A)** - whether authorized users can use it when they need it


## OS Security
### Slide 14 - Trusted Computing Base (TCB)
Suppose the OS promises that the photo editor can access only the photo you selected. Which parts of the system have to work correctly for that promise to hold? Those components form the trusted computing base, or TCB. The reference monitor is the mechanism that checks whether a requested access is allowed.

### Slide 15 - TCB Components
TCB includes hardware as well as software. 
TCB consists of 
 ![[tcb vs nontcb.png|528]]

- Most of the hardware except (I/O devices that don’t affect security)
- Part of the kernel (process creation, proc. Switching, mem  management, file I/0)

### Slide 16 - Reference Monitor
##### Reference Monitor
The most important part of a security Kernel is _reference monitor_, the portion that controls accesses to objects. The reference monitor mediates every access by a subject to an object, allowing only what the security policy permits.
Its checks can be distributed across the code that controls access to files, devices, memory, and interprocess communication. Together, these checks form a boundary that every access must cross.
A _reference monitor_ must be : 
- _tamperproof_, that is, impossible to weaken or disable
- _unbypassable_, that is, always invoked when access to any object is required
- _analyzable_, that is, small enough to be subjected to analysis and testing, the completeness of which can be ensured
### Slide 17 - Bugs and Program Size
As in the previous point Reference Monitor should be _analyzable_, we can also say that TCB should be _analyzable_ as well.

### Slide 18 - Access Control Resources (Protected Resources)
OS protects 
- Hardware : CPU, Memory, Disk Drives
- Software : Files and Processes
We will refer to these resources as "Objects"

### Slide 19 - Protection Domain
A protection domain is a set of _<object, rights>_ pairs. For example, 
	A process might have read access to an input file and write access to an output file. Each pair tells us both which object the process can use and what it can do with that object.

### Slide 20 - Protection Domain Diagram
 Look at `File2` in Domains 1 and 3. Domain 1 lists it with `RW`, so a process in that domain can read and write it. Domain 3 lists the same file with `W`, so a process in that domain can write it. The file is the same. The process’s current domain determines which rights it has.

Can a Process in Domain 3 read File 2. 