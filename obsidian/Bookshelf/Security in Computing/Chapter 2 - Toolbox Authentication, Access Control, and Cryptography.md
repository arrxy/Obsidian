### Authentication
Identification is asserting who a person is. Authentication is proving that asserted identity. If identification asserts your identity, authentication confirms that you are who you purport to be. 
Identities are typically public or well known. Authentication should be private.

### Attacking and Protecting Passwords
Every password can be guessed; password strength is determined by how many guesses are required.
1. **Dictionary Attacks** : Several network sites post dictionaries of phrases, science fiction character names, places, mythological names, Chinese words, Yiddish words, and other specialized lists.
2. **Inferring Passwords Likely for a User**
3. **Guessing Probable Passwords** : Common passwords—such as “qwerty,” “password,” “123456”—are used astonishingly often.
4. **Defeating concealment** : The operating system authenticates a user by asking for a name and password, which it then has to validate, most likely by comparing to a value stored in a table that, of course, has to be stored somewhere. But that table then becomes a treasure trove for evildoers: Obtaining the table gives access to all accounts because it contains not just one but all user IDs and their corresponding passwords. 
   Scrambled passwords have yet another vulnerability.If 2 users have same passwords, both copies will have the same concealed value, so someone who intercepts the table can learn that the 2 users have same password. To counter both these threats, some systems add an extra piece to the concealment process, called the ***salt**.* A salt is an extra data field that is different for each user; it can be something related to the account or user in some way, such as the date the account was created or a part of the user’s name. The salt value is joined to the password before the combination is transformed by concealment.
5. **Exhaustive Attack** : In an **exhaustive** or **brute force** attack, the attacker tries all possible passwords, usually in some automated fashion.

#### Stronger Passwords
1. _Use characters other than just a–z._
2. _Choose long passwords._
3. _Avoid actual names or words_.
4. _Use a string you_ can _remember_.
5. _Use variants for multiple passwords._
6. _Change the password regularly_.
7. _Don’t write it down_.
8. _Don’t tell anyone else_.

#### Authentication Based on Biometrics: Something You Are
- fingerprint
- hand geometry (shape and size of fingers)
- retina and iris (parts of the eye)
- voice
- handwriting, signature, hand motion
- typing characteristics
- blood vessels in the finger or hand
- face
- facial features, such as nose shape or eye spacing


### Using Cookies for Authentication
A **cookie** is a pair of data items sent to a visiting user’s web browser by the visited website. The data items consist of a key and a value, designed to represent the current state of a session between the user and the website. 
There is no way to establish or confirm a cookie’s integrity, and not all sites encrypt the information in their cookies.

### Authentication Based on Tokens: Something You Have
Familiar examples of tokens are badges and identity cards. 
Different kinds of tokens:
1. **Active and Passive Tokens** : **passive tokens** do nothing. A photo or key is an example of a passive token in that the contents of the token never change. **Active tokens** communicate with a sensor. 
2. **Static and Dynamic Tokens** : The value of a **static token** remains fixed. Keys, identity cards, passports, credit and other magnetic-stripe cards, and radio transmitter cards (called RFID devices) are examples of static tokens. Tokens are vulnerable to an attack called skimming. **Skimming** is the use of a device to copy authentication data surreptitiously and relay it to an attacker. A **dynamic token** is one whose value changes. Although it can take several different forms, a dynamic authentication token is essentially a device that generates an unpredictable value that we might call a pass number.

