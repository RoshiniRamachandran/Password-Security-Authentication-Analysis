# Password-Security-Authentication-Analysis

This repository presents a practical study of password security and authentication mechanisms using industry standard tools. The objective of this project is to understand how passwords are stored, how weak passwords are attacked, and how strong authentication methods protect systems from unauthorized access. The project is designed as a hands on cybersecurity lab suitable for students and beginners.

The study begins by explaining how passwords are stored in modern systems. Passwords are never saved in plain text. Instead, they are processed using hashing algorithms that convert passwords into fixed length values. Hashing is a one way process, meaning the original password cannot be reversed from the hash. This is different from encryption, which is reversible. Understanding this distinction is essential for secure system design.

Different hash types are analyzed in this project, including MD5, SHA 1, SHA 256, and bcrypt. Older algorithms like MD5 and SHA 1 are considered weak because they are fast and vulnerable to modern hardware attacks. Stronger algorithms such as bcrypt are slow by design and include salting, which significantly improves security. Identifying hash types is a key step before attempting any analysis.

The primary tools used in this project are Hashcat and John the Ripper. Hashcat is a powerful GPU based password cracking tool that supports multiple attack modes. John the Ripper is a CPU based alternative that is easy to configure and widely used in security labs. Online hash identifier tools are also used to recognize unknown hash formats during analysis.

Password cracking techniques are demonstrated using controlled test hashes. Dictionary attacks use predefined wordlists to guess common passwords efficiently. Brute force attacks attempt every possible character combination and are effective against short passwords. Through these methods, the project shows how weak passwords can be cracked within seconds or minutes.

The analysis highlights why weak passwords fail. Short length, predictable patterns, common words, and password reuse are the main reasons accounts are compromised. The project clearly demonstrates that fast hashing algorithms combined with weak passwords create serious security risks.

Multi Factor Authentication is studied as a defense mechanism. MFA adds an additional layer of security by requiring something the user has or is, such as a one time password or biometric verification. Even if a password is cracked, MFA can prevent account takeover.

The project concludes with recommendations for strong authentication practices. These include using long and complex passwords, modern hashing algorithms like bcrypt or Argon2, enabling multi factor authentication, limiting login attempts, and encouraging password managers. Overall, this repository provides practical knowledge of password attacks and defenses, helping users understand real world authentication security and the importance of strong password policies in protecting digital systems.
