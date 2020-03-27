## Hash the passwords you store in the database

Ik heb de topic hasing passwords onderzocht. Mijn feature is namelijk inloggen en registreren en ik zou ook graag de passwords secure op mijn server willen hebben voor de gebruikers. Ik ben op het internet het volgende tegen gekomen.

Storing passwords in cleartext is the equivalent of writing them down in a piece of digital paper. If an attacker was to break into the database and steal the passwords table, the attacker could then access each user account. This problem is compounded by the fact that many users re-use or use variations of a single password, potentially allowing the attacker to access other services different from the one being compromised. That all sounds like a security nightmare! A more secure way to store a password is to transform it into data that cannot be converted back to the original password. This mechanism is known as hashing.

### What is hashing about?
By dictionary definition, hashing refers to "chopping something into small pieces" to make it look like a "confused mess". That definition closely applies to what hashing represents in computing.
In cryptography, a hash function is a mathematical algorithm that maps data of any size to a bit string of a fixed size. We can refer to the function input as message or simply as input. The fixed-size string function output is known as the hash or the message digest. As stated by OWASP, hash functions used in cryptography have the following key properties:

• It's easy and practical to compute the hash, but "difficult or impossible to re-generate the original input if only the hash value is known."
• It's difficult to create an initial input that would match a specific desired output.
Thus, in contrast to encryption, hashing is a one-way mechanism. The data that is hashed cannot be practically "unhashed".

![hashing](https://cdn.auth0.com/blog/hashing-one-way-road-to-security/hash-flow.png)

### Limitations of Hash Functions
Hashing seems pretty robust. But if an attacker breaks into the server and steals the password hashes, all that the attacker can see is random-looking data that can't be reversed to plaintext due to the architecture of hash functions. An attacker would need to provide an input to the hash function to create a hash that could then be used for authentication, which could be done offline without raising any red flags on the server.
The attacker could then either steal the cleartext password from the user through modern phishing and spoofing techniques or try a brute force attack where the attacker inputs random passwords into the hash function until a matching hash is found.

A brute-force attack is largely inefficient because the execution of hash functions can be configured to be rather long. This hashing speed bump will be explained in more detail later. Does the attacker have any other options?


## Topic 2

## Topic 3

### Bronvermelding

Hash the passwords you store in the database

Arias, D. (2019, 30 september). Hasing Passwords: One Way Road to Security. Geraadpleegd op 26 maart 2020, van https://auth0.com/blog/hashing-passwords-one-way-road-to-security/

Foto: 

Arias, D. (2019). Hashing [Foto]. Geraadpleegd op 27 maart 2020, van https://auth0.com/blog/hashing-passwords-one-way-road-to-security/ 
