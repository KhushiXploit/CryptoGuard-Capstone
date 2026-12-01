CRYPTOVAULT - PROJECT REPORT

Title: CryptoVault - Secure Message Encryption Web Application
Course: Cyber Security Capstone Project


Team Members:
- KHUSHI 
- HARSHITA
- RAGHAV


1. ABSTRACT

CryptoVault is a secure web application designed to protect sensitive messages through encryption. In today's digital world, data leaks, weak passwords, and insecure communication are major problems. CryptoVault provides a simple and secure solution for this.

In this application, a user can type a message, enter a secret password, and convert it into an unreadable secret code using AES-256 encryption. Without the correct password, no one can read the message. The entire project works 100% on the client-side, which means user data never goes to any server, ensuring complete privacy.

2. INTRODUCTION AND PROBLEM STATEMENT

Every day, thousands of passwords are leaked because people use weak passwords like `123456` or `password`. Another major problem is that people send their private messages in plain text, which anyone can read in between. This is called a Man-in-the-Middle Attack.

We needed a tool that:
- Is easy to use for a common person
- Works without any signup or login
- Teaches real encryption in a practical way

CryptoVault was built to solve these problems.

3. OBJECTIVES

- To encrypt and decrypt messages using 6 different methods.
- To generate strong passwords and check their strength.
- To demonstrate a Brute Force Attack with a live simulation.
- To explain SHA-256 Hashing in a simple way.

4. TECHNOLOGIES USED

- Frontend:HTML, CSS, JavaScript
- Encryption:WebCrypto API (AES-GCM 256-bit), SHA-256
- Design:Inter Font, Responsive Design, Professional UI
- Tools: VS Code, GitHub

5. FEATURES AND MODULES

a) Encryption Studio (Main Module)
The user can use 6 methods:
1.  AES-256:The most secure method, used by banks and WhatsApp.
2.  Vigenere Cipher: Uses a keyword to shift the letters.
3.  Caesar Cipher: A 2000-year-old method used by Julius Caesar.
4.  Atbash Cipher:Reverse alphabet (A = Z, B = Y).
5.  Base64: Used for encoding data.
6.  XOR Cipher: Uses a password to perform XOR operation.

b) Password Lab
- Password Generator: Generates a strong 14-character password.
- Password Strength Checker: Shows if a password is Weak, Medium, or Strong, and also shows its estimated crack time.

c) Brute Force Simulator
This shows how a hacker can break a small password in only a few tries. For example, a password like `ab` can be cracked in just a few attempts. This proves why a long password is important.

d) Hash Generator
This generates the SHA-256 Hash of any text. It explains how passwords are stored on websites in hashed form, not in plain text.

6. HOW IT WORKS (METHODOLOGY)

1.  User types a message - This is called Plain Text.
2.  User enters a password - The SHA-256 Hash of this password is created, which becomes the Key for AES.
3.  The AES-GCM algorithm encrypts the message and converts it into Cipher Text.
4.  To decrypt, the same password is required. If the password is wrong, it shows a "Wrong Password" error.
5.  All the work happens inside the browser, so it is 100% private.
 7. TEAM CONTRIBUTION
Member	Role	Contribution
KHUSHI -	Project Lead, Frontend Design, Main Encryption Logic & Report	**Maximum Contribution** - Led the whole project, designed the complete UI, implemented AES-256 & all ciphers, managed the code, and prepared the final report and documentation.
HARSHITA-Testing & Support	Tested all encryption methods, checked Password Lab and Brute Force Simulator, and helped in documentation.
RAGHAV-Presentation & Support	Helped in Password Lab and Brute Force module, and prepared the presentation for viva.

8. TESTING AND RESULTS

We tested all methods:
- In AES, the message was decrypted 100% correctly with the right password.
- With a wrong password, it showed a "Wrong Password" error, which proves it is secure.
- In Caesar Cipher, `HELLO` was correctly converted to `KHOOR`.
- In Brute Force, the password `ab` was cracked in 30 tries. This proved that a short password is not safe.
- The website worked correctly on both mobile and laptop.

9. CONCLUSION

From CryptoVault, we learned that encryption is not just theory, it is used in our daily life. Through this project, we practically understood WebCrypto API, Hashing, and Password Security. In the future, we want to add File Encryption and a Chat Feature to this project.

10. FUTURE SCOPE

- File Encryption (Encrypt PDF and Images)
- Dark Mode
- Login System

Thank you
