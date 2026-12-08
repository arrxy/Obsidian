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


## OS Security & Controlling Access to Resources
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

### Slide 21 - Least Privilege
Let's go back to the example of photo editor. To crop one picture, it needs to read that picture and save the result somewhere. Least privilege means giving it the permissions needed for that job. If the app has a bug, the permissions we gave it help determine how much else the bug can affect.

### Slide 22 - Processes and Protection Domain
The rights a process has can change while it runs. A service might need extra privileges while it starts up, then drop them before it begins handling requests. After that change, the process can perform fewer operations. That’s an example of moving to a more restricted protection domain.

### Slide 23 - The UNIX Protection Model
In UNIX the process and group tuple helps OS to identify it's access rights. 

### Slide 24, 25, 26- Cryptographic Capability
The slides have enough information.
***Kerberos*** *protocol* - Kerberos is a network authentication protocol that lets you sign in once and then prove your identity to multiple services using short-lived tickets.
*A login cookie is a familiar example. After you sign in, the website gives your browser a cookie that identifies your session. If the cookie is signed, the server can detect whether its contents were changed.*

## Former Models of Secure Systems
### Slide 28 - Multilevel Security
- Give users **clearances** and documents **classification labels**, such as Confidential, Secret, and Top Secret.
- "Once we’ve labeled everything, we still need rules for how information can move between levels."
### Slide 29 - Bell-LaPadula
1. No READ UP - A process running at **Secret** can’t read a **Top Secret** file.
2. No WRITE DOWN - A process running at **Top Secret** can’t write to a **Secret** file, where someone with lower clearance could read what it wrote.
### Slide 30 & 31- Multilevel Security Systems
To read a document, you need **both** a high enough clearance **and every compartment** listed on the document.
Let the clearances be Classified, Secret and Top Secret, with Top Secret being the highest level of clearance.
_Warplan_ - ***Pat*** (NO, level low) ***Chris*** (No, level satisfied, compartments missing)
_Runway_ - ***Pat*** (NO, level satisfied, compartments missing) ***Chris*** (YES)
*Sonar* - ***Pat*** (NO, level low) ***Chris*** (No, level satisfied, compartments missing)
_Torpedo_ - ***Pat*** (YES) ***Chris*** (No, level satisfied, compartments missing)

### Slide 32 - Convert Channels
Even when the OS blocks a direct transfer, processes can still affect shared resources. If one process’s workload changes how long another process waits, that delay can reveal information.
One information can hide other informations 

### Slide 33 - Stenography
Hiding Data inside other data
### Slide 36 & 37 & 38 - Zebra example
Every pixel has three color values: red, green, and blue. Each value is stored in eight bits. If we replace the last bit with a bit from our message, the color value changes by at most one. For example, a red value of 100 might become 101. That difference is so small you probably wouldn’t see it.
Do that across enough pixels, and you can hide an entire message in the photo. The receiver can recover it by reading those last bits in the same order.
### Slide 39 - DL Stenography
In the zebra example, we hid a message by changing the last bit of some color values. This slide takes that idea further. What if we wanted to hide an entire photo inside another photo of the same size?
The researchers trained two neural networks together. The first takes the cover photo and the secret photo, then makes small changes across the cover photo to hide the secret. The second network sees only the modified photo and tries to reconstruct the secret.

## Cryptography Basics
### Slide 41 - Cryptography
Cryptography is encrypting your message so that only the person who is supposed to receive your message understands it. 
### Slide 42 - Kerckhoffs’s Principle
Even when your attacker knows your Algorithm, if the key is public, he should not be able to decrypt it
### Slide 43 - Secret Key Cryptography
Explain with the help of next slide Caesar Cipher.
### Slide 44 - Caesar Cipher
Algorithm: take each letter and shift it forward in the alphabet by n letters.
Here the key is n. 
With modern computing powe, you can just brute force every possible combinations, and you will. get your decrypt message without key in a matter of seconds
### Slide 45 - Modern Secret Key Cryptography
Stronger Algorithm exists, example ***AES***, makes it difficult (impossible as of now) to draw relationships between input and output without the secret key
### Slide 46 - The Key Distribution Problem
Sharing the key is a major problem, what if the key is compromised in transit. Here Public Key Cryptography comes to play
### Slide 47 - Public and Private Keys
Now instead of a secret key, we have a pair of keys. Public key and Private Key. 
Public Key can be broadcasted, but private key as the name suggests 
### Slide 48 - Public-Key Algorithms
### Slide 49 - Key Exchange
### Slide 50 - Diffie–Hellman Paint Analogy
### Slide 51 - Hash Functions
### Slide 52 - 