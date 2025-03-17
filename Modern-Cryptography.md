**Cryptography:** is the practice and study of techniques for secure communication in the presence of third paries who is always listening and trying to steal data

**Confidentiality:** prevent sensitive information form reaching the wrong people, while making sure that the right people can in fact get it.

- I want my data to be seen by adversarys, but no one can see it except who i am sending it to

**integrity:** involves maintaining the consistency, accuracy and trustworthiness of data over its entire lifecycle. data must not be changed in transit, and steps must be taken to ensure that data cannot be altered by unauthorized people

**Non-repudiation:** Non repudiation is the assurance that someone cannot deny something. Typically, repudiation refers to the ability to ensure that a party to a contract or a communication cannot deny the authenticity of their signature on a document or the sending of a message that they originated
- assurance that someone cannot deny something: typically done through signatures

**plaintext:** Data we are sending before encrpytion

**ciphertext:** Encrypted data with a key

**Key:** A parameter that determines the functional output of a cryptographic algorithm


**Applications of Cryptography:**
* Message integrity: Provides means and tools to ensure that messages are not tempered with
* Electronic payments: Securing payment data, clearing checks
* Secure Voting (E2E system): 
* Online games:
* User Authentication:

**Kerckhoffs principle**
Kerckhoffs gave a practical, experience-based approach, including some design principles for military ciphers:

1. System must be practically, if not mathematically, indecipherable
2. it must not be required to be secret, and it must be able to fall into the hands of the enemy without inconvenience
3. Its key must be communicable and retainable without the help of written notes and changeable or modifiable at the will of the correspondents
4. It is necessary, given the circumstances that command its application, the system be easy to use, requiring neither mental strain nor the knowledge of a long series of rules to observe

**Symmetric and Asymmetric**

Symmetric: Uses a pair of keys, key one for encryption and key two for decryption

Asymmetric: Uses one key for encryption and decryption

**Cryptographic systems are categorized according to:**

1. The operation used in transferring plaintext to ciphertext:
* **Substitution:** each element in the plaintext is mapped to another element
* **Transposition:** the elements in the plaintext are rearranged

2. Number of keys used:
* **Symmetric** (private-key): one key is used through the process
* **Asymmetric** (public key): Two keys are used

3. The way plaintext is processed: 
* **Block Cipher**: inputs are processed one block at a time, producing a corresponding output block
* **stream cipher**: Stream cipher: Inputs are processed continuously, producing one element at a time