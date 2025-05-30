**Encryption and Hashing in Cybersecurity**

* **Purpose:** Both encryption and hashing are essential for maintaining privacy and securing data.

* **Encryption:** Think of encryption like a lockbox. It transforms data into unreadable content, which can only be reversed back to readable data by the owner with the decryption key.

  * **Symmetric Encryption:** Uses one single key for both encryption and decryption.

  * **Asymmetric Encryption:** Uses two different keys: a public key for encryption and a private key for decryption. For example, HTTPS uses asymmetric encryption to secure data between your browser and websites.

![image](https://github.com/user-attachments/assets/45e9749b-5255-4e58-9035-3bdabd187ec1)

* **Types of Data Encryption:**

  * **Data at Rest:** Data stored on devices like USBs, hard drives, or in the cloud. Encrypting this data makes it virtually useless to hackers if they gain access, as they cannot decrypt it without the keys.

  * **Data in Transit:** Data traveling across networks, such as the internet or a company network. Encryption ensures the data remains secure during transmission. HTTPS is an example of this type of encryption.

  * **Data in Use:** Data actively being processed by applications or users. This data is stored temporarily in secure environments like CPU and RAM, ensuring it remains protected while in use.

* **Hashing:** Hashing is a method for secure verification, fundamentally different from encryption. Instead of scrambling data, hashing processes data through a mathematical algorithm to produce a fixed-length output known as a hash value. This value acts as a digital fingerprint for the data. Hashing doesn't use keys and is designed to be irreversible, making reverse-engineering practically impossible.

  * **Example of Hashing:** Websites store the hash value of your password instead of the actual password. If the data is compromised, only the hash values are exposed, which are useless to attackers without the original data.

![image](https://github.com/user-attachments/assets/6072d35f-e72e-400c-ba20-2b4f005b7ac0)

---

![NotebookLM Mind Map (2)](https://github.com/user-attachments/assets/02558fd6-d55e-464d-8d68-7c895ce77166)
