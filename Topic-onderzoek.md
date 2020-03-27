## Hash the passwords you store in the database

Ik heb de topic hasing passwords onderzocht. Mijn feature is namelijk inloggen en registreren en ik zou ook graag de passwords secure op mijn server willen hebben voor de gebruikers. Ik ben op het internet het volgende tegen gekomen.

Storing passwords in cleartext is the equivalent of writing them down in a piece of digital paper. If an attacker was to break into the database and steal the passwords table, the attacker could then access each user account. This problem is compounded by the fact that many users re-use or use variations of a single password, potentially allowing the attacker to access other services different from the one being compromised. That all sounds like a security nightmare! A more secure way to store a password is to transform it into data that cannot be converted back to the original password. This mechanism is known as hashing.

### What is hashing about?
By dictionary definition, hashing refers to "chopping something into small pieces" to make it look like a "confused mess". That definition closely applies to what hashing represents in computing.
In cryptography, a hash function is a mathematical algorithm that maps data of any size to a bit string of a fixed size. We can refer to the function input as message or simply as input. The fixed-size string function output is known as the hash or the message digest. As stated by OWASP, hash functions used in cryptography have the following key properties:

• It's easy and practical to compute the hash, but "difficult or impossible to re-generate the original input if only the hash value is known."
• It's difficult to create an initial input that would match a specific desired output.
Thus, in contrast to encryption, hashing is a one-way mechanism. The data that is hashed cannot be practically "unhashed".

![hashing](data:image/png;base64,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)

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
