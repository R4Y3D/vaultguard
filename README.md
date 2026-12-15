# CISC 6660 Applied Cryptography: Password Manager Project

**Course:** CISC 6660 Applied Cryptography, Fordham University  
**Instructor:** Dr. Mohamed Rahouti  
**Team Members:** Shamia Shanaha ([@ShamiaShanaha](https://github.com/ShamiaShanaha)) and Rayed Jawad ([@R4Y3D](https://github.com/R4Y3D))  
**Research Paper:** [VaultGuard: A Practical Local Password Manager Using Authenticated Encryption and Password-Based Key Derivation](#8-research-paper)  

---

## 1. Project Overview

This repository contains the source code, local web interface, evaluation scripts, and test suite for our Applied Cryptography implementation project. The application is a local password manager that lets users create encrypted vaults, unlock them with a master password, store and manage credentials through an interactive web interface, and inspect the underlying cryptographic primitives in real time.

Rather than relying on basic symmetric encryption alone, the system uses Authenticated Encryption with Associated Data (AEAD) to protect both confidentiality and integrity. Unlocking a vault derives a 256-bit symmetric key from the master password using PBKDF2-HMAC-SHA256. Any unauthorized modification to the vault file is detected and rejected before decrypted data is exposed.

---

## 2. Cryptographic Specifications

All cryptographic operations run on the Python backend using the `cryptography` (pyca/cryptography) library.

* **Key Derivation Function (KDF):** PBKDF2 with HMAC-SHA256
  * Iteration count: 600,000 rounds (following OWASP and NIST guidance)
  * Output key length: 32 bytes (256 bits)
* **Encryption Algorithm:** AES-256 in Galois/Counter Mode (AES-GCM)
  * Nonce length: 12 bytes (96 bits), generated randomly via `os.urandom()` on every write
  * Authentication tag: 16 bytes (128 bits), verified during decryption before returning plaintext
* **Write Safety:** Atomic file replacement (`.tmp` write with flush, `os.fsync`, `0o600` permissions, and `os.replace`) to prevent vault corruption during updates or master password rotation.

### Distinguishing Salt vs. Nonce

| Property | Salt | Nonce (Initialization Vector) |
|---|---|---|
| **Primary Purpose** | Defeats precomputed dictionary and rainbow table attacks | Ensures unique ciphertext streams even when encrypting with the same key |
| **Used In** | Key derivation (PBKDF2) | Authenticated encryption (AES-GCM) |
| **Size** | 16 bytes (128 bits) | 12 bytes (96 bits) |
| **Lifecycle** | Generated once when vault is created; persists across normal writes; rotated only on master password change | Generated fresh on every single write operation |
| **Storage** | Plaintext in vault header | Plaintext in vault header |

---

## 3. Vault File Format

Each encrypted vault is persisted as a single JSON file (`.vault`) under `vaults/`:

```json
{
  "version": 1,
  "kdf": "pbkdf2-hmac-sha256",
  "iterations": 600000,
  "nonce": "<base64 encoded 12 bytes>",
  "salt": "<base64 encoded 16 bytes>",
  "ciphertext": "<base64 encoded payload + 16-byte tag>"
}
```

The decrypted payload contains a structured list of credentials:

```json
{
  "entries": [
    {
      "id": "c8a14b62-1b12-4c28-bf3a-97a61d152a55",
      "site": "example.com",
      "username": "user@example.com",
      "password": "sample_dummy_password",
      "notes": "optional label",
      "created_at": "2026-11-30T20:00:00Z"
    }
  ]
}
```

---

## 4. Repository Layout

```
.
├── README.md                  # Project overview, specs, and setup instructions
├── requirements.txt           # Project dependencies
├── vault/                     # Core cryptographic engine, storage, and session auth
│   ├── __init__.py
│   ├── crypto.py              # PBKDF2 derivation, AES-256-GCM encrypt/decrypt
│   ├── storage.py             # Vault JSON serialization and atomic writes
│   └── auth.py                # Session auto-lock and master password re-keying
├── cli/
│   ├── __init__.py
│   └── generator.py           # Random password generator and strength checker
├── web/                       # Interactive local web UI (Flask + HTML/CSS/JS)
│   ├── __init__.py
│   ├── app.py                 # Local HTTP API bound to 127.0.0.1
│   ├── templates/index.html   # Vault Manager and Crypto Inspector workspace
│   └── static/
│       ├── styles.css
│       └── app.js
├── demos/                     # Controlled cryptographic evaluation scripts (dummy data only)
│   ├── __init__.py
│   ├── debug_mode.py          # Step-by-step intermediate hex/base64 pipeline
│   ├── tamper_demo.py         # Single-byte flip and AES-GCM tag rejection
│   ├── salt_demo.py           # Derived key isolation across independent salts
│   ├── brute_force.py         # Bounded wordlist experiment reporting guesses/sec
│   └── benchmark.py           # KDF and AES-GCM latency measurements
└── tests/                     # Automated test suite
    ├── __init__.py
    ├── test_crypto.py         # Core cryptographic primitive tests
    ├── test_storage.py        # Storage, re-keying, and session auto-lock tests
    └── test_web.py            # Web API and demo integration tests
```

---

## 5. Security Demonstrations

Per professor feedback, evaluation focuses on controlled cryptographic proofs using dummy credentials only:

1. **Ciphertext Opacity:** Inspecting any `.vault` file directly (from disk or via the UI's "Inspect Raw File" dialog) shows random-looking base64 ciphertext with no readable credentials.
2. **Tamper Detection (`demos/tamper_demo.py`):** Flips 1 bit inside the ciphertext payload and attempts to open the vault. AES-GCM authentication tag verification fails immediately and rejects the vault before exposing any data.
3. **Salt Isolation Proof (`demos/salt_demo.py`):** Creates two vaults using identical dummy master passwords but independent 16-byte salts, outputting the derived 256-bit keys in hex to prove `Salt_A != Salt_B` yields `Key_A != Key_B`.
4. **Bounded Brute-Force Rate (`demos/brute_force.py`):** Runs a bounded dictionary test against a weak password (`letmein`) and a strong 20-character random password, reporting measured guesses per second and projected throughput at 600,000 PBKDF2 iterations.
5. **Debug Pipeline Inspector (`demos/debug_mode.py`):** Steps through key derivation, nonce generation, ciphertext, and authentication tag verification at each milestone in the web UI or terminal (`python -m demos.debug_mode --pause`).

---

## 6. Project Roadmap and Status

* **Week 1 (Nov 15 to Nov 21): Cryptographic Core** (Completed)
  * `vault/crypto.py`, `vault/storage.py`, `cli/generator.py`, and unit tests.
* **Week 2 (Nov 21 to Nov 28): Auth, Web UI, and Vault Lifecycle** (Completed)
  * `vault/auth.py` (inactivity auto-lock and salt-rotating master password changes).
  * `web/` (clickable local web UI for create, unlock, search, add, copy with 15s auto-clear, delete, re-key, and raw vault inspection).
* **Week 3 (Nov 28 to Dec 05): Demonstrations and Benchmarking** (Completed)
  * Interactive web demos and standalone scripts in `demos/`, plus integration tests in `tests/`.
* **Week 4 (Dec 05 to Dec 12): Final Paper and Presentation** (In Progress)
  * IEEE single-column report (10 to 20 pages, at least 5 cited references).
  * 15-minute live presentation and demonstration on Saturday, Dec 12.

---

## 7. Setup and Usage

### Prerequisites
* Python 3.11 or higher
* Git

### Installation

```bash
git clone https://github.com/R4Y3D/cisc6660-password-manager.git
cd cisc6660-password-manager

python -m venv .venv
# Windows:
.venv\Scripts\activate
# macOS / Linux:
# source .venv/bin/activate

pip install -r requirements.txt
```

### Launch the Interactive Web UI

```bash
python -m web.app
```

Open `http://127.0.0.1:5000` in your browser (it opens automatically by default).

### Run Standalone Demos and Tests

```bash
# Run full test suite
python -m pytest -v

# Run standalone demos (dummy credentials only)
python -m demos.debug_mode --pause
python -m demos.salt_demo
python -m demos.tamper_demo
python -m demos.brute_force
python -m demos.benchmark
```

---

## 8. Research Paper

<details open>
<summary><strong>VaultGuard: A Practical Local Password Manager Using Authenticated Encryption and Password-Based Key Derivation</strong> (Click to collapse/expand)</summary>

### VaultGuard: A Practical Local Password Manager Using Authenticated Encryption and Password-Based Key Derivation

**Shamia Shanaha**  
Department of Computer and Information Science, Fordham University, New York, NY, USA — `sshanaha@fordham.edu`

**Rayed Jawad**  
Department of Cybersecurity, Fordham University, New York, NY, USA — `rjawad1@fordham.edu`

> *Course: CISC 6660: Applied Cryptography. Instructor: Mohamed Rahouti, Ph.D. Date: December 2026.*

---

#### Abstract

In today's modern age, the average person holds dozens of online accounts and credentials. These people rely on these accounts every day, whether it be for work, school, or personal use. Due to everyone utilizing and holding multiple of these accounts, people unfortunately tend to get into the bad habit of reusing the same weak passwords across multiple websites/services. Password managers were created to solve this exact issue. Overall, we should do our best to both encourage credential hygiene by letting people store everything in one place and use one master password to decrypt, and to make it as easy as possible for the average person to be effective. This is why, for this project, we created VaultGuard, a graphical, interactive local password manager that includes one inspection mode that will visually show users how their data will be encrypted.

Since we want to integrate both authenticated and key encryption using known code, we did not go out of our way to build our own encryption. In Python, we will use a library to perform both authenticated encryption through AES-256-GCM and key derivation through PBKDF2-HMAC-SHA256. We will also include a randomly generated 16-byte salt in each vault file to ensure that even if people use the same master password, their keys will still differ. Additionally, each save will also include a randomly generated 12-byte nonce to ensure that no pattern is shared between saves. Ultimately, to detect any accidental or intentional tampering, the application will first check a 16-byte authentication tag before saving or showing any changes to the user. Furthermore, VaultGuard will use atomic replacement and temporary files to save updates. This is so that, when we experience power loss or crashes during a master password change, it cannot result in destroying the vault.

In order to validate our security claims without exposing actual secrets, we built five isolated demonstration tools that run solely on dummy data. Our demonstration tools are a bounded password guessing test, a single byte tampering test, a salt key isolation proof, a timing test, and a detailed walkthrough of how cryptography functions. We successfully passed all fifteen of our automated tests and confirmed that our solution is both usable in practice and effectively defends against password tampering and offline theft. As this was confirmed, we were sure that the solution effectively balances robustness against offline credential tampering and theft with usability.

**Index Terms:** AES-GCM, PBKDF2, Authenticated Encryption, Password Manager, Key Derivation

---

#### I. Introduction

##### A. Background and Motivation

Being alive today in the modern world means being a user. What do I mean by this? Well, modern daily life requires the majority of people to maintain accounts. These accounts are responsible for holding sensitive sections of people's lives such as banking, school portals, email, healthcare, and social media. With all of these different kinds of accounts, having to remember a unique, yet complex password for every website is like having to juggle while reciting every US state in alphabetical order. This is nearly impossible for the modern day user. So as a result, many fall back on short, predictable passwords or even get into the bad habit of reusing the same password across different sites [1]. The reason why this is bad practice is because the moment one website suffers from a data breach, attackers now know to take those leaked passwords and try them into other websites. This is a very common tactic known as credential surfing and those who reuse passwords fall victim to it.

A password manager can solve this bad habit by storing all website credentials in one encrypted file called a vault. A user now only really needs to be able to remember one master password to be able to open this vault. However, simply just encoding the data in order to make it look and appear random does not mean it is now a secure password manager [1]. A password manager that utilizes weak key generation or even utilizes the same encryption settings over and over, and doesn't even check for changes to a file or maybe even has the ability to lose data in the event of a program crash, can all potentially risk this sensitive data with an offline attack or just losing the data completely and being locked out of all your accounts. This is why we created VaultGuard. VaultGuard is a local password manager. We created this as a way to connect the cryptography used in class to actual programming and real-life use cases. With this program, we can look at all the different combinations of confidentiality, integrity, and authentication that are used to ensure the security of our data [1]. A local password manager like this is able to combine all three of these goals into one application. It would allow everyday users to be able to easily log into various accounts locally on their own computer without having to rely on third-party cloud services, which frankly can get leaked.

##### B. Summary of the Cryptographic Basis

Several fundamental cryptographic structures are utilized by VaultGuard. Based on the Python cryptography library `pyca/cryptography`, VaultGuard utilizes two widely recognized and widely adopted implementations. The first is the Password-Based Key Derivation function 2 with HMAC-SHA256 (PBKDF2-HMAC-SHA256) [3], [5]. This function generates a 256 bit secret key from a randomly generated 16 byte salt and a master password input by the user using 600,000 iterations. This adheres to the current recommendations for storing passwords from OWASP [6]. The 600,000 iterations provide a small delay to the legitimate user, while causing a high computational cost to an attacker performing millions of attempts [3], [6].

The second is the Advanced Encryption Standard [2] in Galois/Counter Mode using a 256 bit key (AES-256-GCM) [4]. AES-256-GCM is an authenticated encryption scheme, meaning it implements two functions [4]. It encrypts the user's stored passwords such that only someone with the key could read them. Additionally, it makes sure to add a 16 byte authentication tag. This tag could be compared to and is similar to a wax seal on an envelope. If any single bit within the encrypted data is altered, the authentication will automatically fail and the vault will not open. For each encryption operation a new 12 byte random nonce is generated to ensure that opening the vault twice will not result in the same encryption of the data [4].

##### C. Summary of System Design

VaultGuard aims to separate the day to day use of a password manager from the technical implementations so that end users are not overwhelmed and instructors and students can still examine all the cryptographic implementations. The core components are split into clean Python files for password generation, session management, file security, and the cryptographic implementations. On top of these are a local implementation of a web interface ran on the user's computer. There are two sections in this interface. The first is the **Vault** section which functions similarly to a typical password manager. Users can create or open a vault, search existing passwords, generate random passwords, copy passwords with an auto clear from the clipboard after 15 seconds, edit or remove passwords, change their master password, and utilize an auto lock based on inactivity. The second section is **Behind the Curtain** which serves as a lab to allow users to examine the actual encrypted vaults and also run other security implementations using example passwords.

##### D. Summary of Validation

To confirm that VaultGuard works correctly for both malicious and benign purposes, we have conducted three checks. First, we have developed fifteen unit and integration tests with `pytest` to ensure that the following functionalities work as expected. These include extracting salts, being able to change the master password, resisting tampering, having fresh nonces, encrypting and decrypting data, and using APIs through the web interface. We also created five standalone and interactive programs to test encryption opacity, intermediate value outputs, separation of derived keys based on salt, detecting a change to a single byte, and a limited rate for attempting a word list. Finally we tested the runtime of both the PBKDF2 key derivation and the AES-256-GCM to ensure that security does not significantly affect everyday use.

---

#### II. Cryptographic Background

This section explains the cryptographic ideas behind the password manager.

##### A. Confidentiality, Integrity, and Authentication

A password manager has to meet three security goals [1]. The first is confidentiality where only someone with the right key can read the saved data [1]. The second is integrity where if anyone changes the data the change is detected [1]. The third is authentication where the data can be shown to come from someone who has the secret key [1]. Authentication is used in two meanings for this project. The first meaning is the user proves they know the master password. The second meaning is that the data is tagged to show that it was created with the proper key. In this project, because the key is created from the password, a tag indicates that the individual knows the password.

Encryption gives only confidentiality because it keeps the data a secret but it does not detect any changes [1]. One potential issue would be if someone altered an encrypted file and the program decrypted it without ensuring that the data was the same. Otherwise, the program would potentially accept altered data without warning. Because the vault is stored on disk, other people and programs may be able to copy or change it. Because of this, there are three goals that require authenticated encryption to meet. Using AES-256 ensures that data is confidential in this project. The authentication tag from AES-GCM provides integrity and authentication [4]. The program does not store the master password or a hash of it, instead it only checks if the master password tag is verified after the key was made.

##### B. Cryptographic Hash Functions and HMAC

A hash function takes data of any length and outputs a short output of fixed length called a hash. The same input always gives the same hash. If the input changes even slightly the hash changes completely. A secure hash function has three properties. The first is that the hash cannot be used to find the input it came from. The second is that even if you have an input it is computationally infeasible to find another unique input that would produce the same hash. Finally, it is not practical to find two different inputs that produce the same hash. Because a hash does not require a key, anyone can compute it [1]. Because of this, there is no way to tell who originally created the message.

To solve this, a solution is to use a hash based message authentication code, also known as HMAC, by including a secret key in the process. There are two steps to using HMAC. The first step is to hash the message together with one version of the secret key. Second, it combines this with a transformed secret key. Those that know the secret key will be able to calculate the proper HMAC to demonstrate that the data has not been altered and that they possess the key [5]. In this project, HMAC-SHA256 is not directly used to secure any data that is stored by the user. Instead, it is used as part of PBKDF2 to transform the master password into an encryption key. Additionally, there is no individual HMAC that is attached to the vault file since the AES-GCM authentication tag already securely does this to provide overall integrity to the vault.

##### C. Password-Based Key Derivation

Now, the final component is to derive a key from the master password. Using a key derivation function, passwords are transformed into a 32-byte key that is difficult to guess because AES-256 requires a key of this specific length and difficulty to predict [2], [3]. A password based KDF is slow on purpose because if someone steals the vault file they can brute force the password [3]. Making each guess slow limits how many guesses they can try each second. Hashing the password once with SHA-256 would be fast so an attacker could try a very large number of guesses per second.

The KDF used in this project is PBKDF2. It takes five inputs which is a function to repeat which is HMAC-SHA256, the password, a salt, an iteration count, and length of the key to produce. A salt is a random value that is stored with the vault. The iteration count is the number of times the function is repeated. PBKDF2 works by applying the function to the password and the salt [7]. Then it applies the function again to the previous result. It then repeats this until the function has been applied as many times as the iteration count says. Lastly it combines all the results with exclusive OR that compares two values bit by bit to make a key [7]. This project uses PBKDF2-HMAC-SHA256 with 600,000 iterations, a 16 byte salt, and a 32 byte output. With the key made the next step is to use it to encrypt data.

##### D. Symmetric Encryption

Encryption with this key uses symmetric encryption which means the same secret key is used to encrypt and decrypt. AES is the symmetric cipher and works on blocks of 128 bits and supports keys of 128, 192, or 256 bits [2]. This project uses a 256-bit key and the key is never written to disk. Instead it is made again from the master password each time the vault is unlocked. AES by itself encrypts only one block by 16 bytes [2]. To encrypt more data it is used in a mode of operation [8]. ECB encrypts each block separately with the same key. This means that two identical blocks of plaintext are encrypted into two identical blocks of ciphertext. An attacker who sees the ciphertext can tell which blocks of the original data were the same so patterns in the data are still visible.

Other modes avoid this by having a starting value that is different for each message and some of these are Cipher Block Chaining and Counter [8]. With Counter mode the cipher encrypts a series of counter values to make the keystream [8]. The keystream is then combined with the plaintext using exclusive OR [8]. The modes keep the data a secret but they do not detect any changes. In CTR if an attacker flips one bit in the ciphertext the same bit flips in the decrypted plaintext which then gives no error. A password manager needs to detect this.

##### E. Authenticated Encryption

Authenticated encryption with associated data does encryption and integrity protection all in one step [1], [9]. In order to encrypt it will take a key, a nonce, the plaintext, and optional associated data. It then gives the ciphertext and an authentication tag. A nonce is the value that is used only once with a given key [4]. It first checks the tag. Only if the tag is correct will it return the plaintext [4], [9]. In this project, the `AESGCM` class is used to return the ciphertext appended with a 16 byte tag. The salt and iterations are stored in the plaintext but altering either will lead to a different key that would fail the tag check. Because failing the tag check would not indicate whether it was bad data, the data had been changed, or if the key was wrong, both scenarios are shown in the error message.

##### F. Salt vs. Nonce

The salt and the nonce are both random values that are stored in the vault file. The salt is an input to the key derivation function [3]. Using a salt ensures that each vault produces a different derived key, preventing an attacker from reusing precomputed guesses or test one guess against many vaults at once. In this project, the salt is generated when the vault is initially created and remains consistent whenever data is saved to the vault. Only when the master password is updated will a new salt be used. The nonce is used as input within AES-GCM to ensure that each encryption produces different keystreams even if the key is the same. In this project, a new nonce is generated with every encryption, specifically every time the vault is saved. Both the salt and nonce are stored in the vault header in plain text as random bytes.

---

#### III. System Architecture and Design

This section shows what the password manager is built to protect against, how the code is organized and how the vault is stored on a disk.

**Table I: Salt vs. Nonce**

| Property | Salt | Nonce |
|---|---|---|
| Used In | Key derivation (PBKDF2) | Encryption (AES-GCM) |
| Purpose | Make the key different for every vault | Makes every encryption use a different keystream |
| Size | 16 bytes | 12 bytes |
| Secret | No | No |
| Created | Once when the vault is created | For every encryption which means every save |
| Changes when | The master password is changed | The vault is saved |
| Stored In | Vault file header in plain text | Vault file header in plain text |
| If reused | The same password gives the same key in different vaults and guesses can be tested against many vaults at once | The same keystream is used twice which reveals how the two plaintexts relate and allow forged tags |

```mermaid
flowchart LR
    S["16-byte Salt<br/>(Vault create / password change)"] --> KDF["PBKDF2-SHA256<br/>(Password + Salt, 600,000 rounds)"]
    KDF --> K["256-bit Key<br/>(Unique per vault and password)"]
    N["12-byte Nonce<br/>(Fresh on every vault save)"] --> GCM["AES-256-GCM<br/>(Key + Nonce + Plaintext JSON)"]
    K -.-> GCM
    GCM --> CT["Ciphertext + 16B Auth Tag<br/>(unique stream)"]
```

*Fig. 1. Comparison of the salt lifecycle in PBKDF2 key derivation and the nonce lifecycle in AES-256-GCM encryption.*

##### A. Threat Model

A threat model shows what a system protects, what it protect against, and what it does not protect against. In this project, the system protects saved login details such as the username, password, note, and site name. It also protects the encryption key which is made using the master password and a random salt. There is currently one kind of attacker which is someone who has a copy of the vault file but not the master password. They can read the file as many times as they want and try as many guesses of the master password and change the file before giving it back to the program. The design responds to these actions. Passwords, notes, usernames, and site names will not be visible in the file because the data is encrypted using AES-256-GCM. To make guessing the master password as slow as possible each time, it uses PBKDF2 with 600,000 iterations. Due to the use of a random salt, the attacker would have to do this same amount of work for every vault. Upon reading the file, the application will check to see if the AES-GCM authentication tag indicates if the encrypted payload has been modified. If it does not match, the application will raise an error and nothing will be displayed.

Two risks are addressed without requiring access to the file copy. The first risk is that if the program is left open, the session will automatically lock itself after 300 seconds of being inactive to erase the stored key. The second risk is that when copying a password through the web interface, it will be automatically erased from the clipboard after 15 seconds. One thing the program does not mitigate is malware or having someone else able to use the computer while the vault is open. The program has to hold the key and show the saved passwords so anything that can watch the program can see those passwords. In addition, the slow key derivation limits how fast the attacker can guess but it cannot stop the attacker from eventually finding a very weak master password.

##### B. Module Architecture

VaultGuard consists of five sections which are cryptographic functions, web interface, password generator, example scripts, and testing. Figure 2 illustrates how each primary section is linked. Beginning with the request through the browser, it connects to the web application, which calls the session. From there, the session utilizes the storage to both read and write the vault file. Additionally, encryption and decryption are handled through the cryptographic functions, which also handle key generation. Only the interface is displayed through the browser. To secure an actual vault, the key is never sent to the browser as this occurs in the back end, and the saved passwords are only sent to the browser after being decrypted. The web application is located in the `web` folder. This is a Flask application that only listens on `127.0.0.1`. This is the interface to the vault, which sends a page to the browser after being called upon to receive requests that the page needs. It can make and unlock a vault, search, add, edit and delete entries, change the master password, and show the raw vault file. The page has two views which are the **Vault** and the **Behind the Curtain**.

The web application then passes each request to `vault/auth.py` which manages the session. While the vault is unlocked this module holds the key in memory. It updates, deletes, adds entries, and changes the master password by generating a new encrypted file, new key and new salt. It also attempts to erase the stored encryption key by writing zeros and locks the vault after being inactive for a certain amount of time. In order to handle both tasks, there are two modules which are the storage module and crypto module. First, the storage module (in `vault/storage.py`) writes to and reads from a file by using atomic writing to save the file, converting between binary and base64, and validating the salt, nonce, and iteration count in the header. Second, the crypto module (in `vault/crypto.py`) generates the random salt and nonce, gets the key using PBKDF2-HMAC-SHA256, and handles both encrypting and decrypting data using AES-256-GCM. In the case of decryption, if the tag does not check out, an error is raised as a tamper error and nothing is returned.

Another part of the web application that utilizes a separate module is `generator.py` in the `cli` folder, where it both generates and evaluates the passwords that are created by the users. Using Python's `secrets` module, a random password is created and evaluated as either weak, okay, or strong. Additionally, there are also functions to both demonstrate and evaluate the design. Within the `demos` folder there are five scripts that evaluate the cryptographic functionality using dummy data which is a run down of encryption, tamper test, salt test, bounded password guessing test, and a benchmark. This can also be demonstrated through the web interface. Within the `tests` folder are all of the automated tests for the web interface, storage and session functionality, and the cryptographic functions.

In addition, Figure 2 also shows the backend boundary and the vault file on disk. The backend boundary has the web app, the session code, the storage code, the crypto code, and the generator. What the storage module does is it reads and writes the vault file using an atomic write so if something happens to the user's computer during the saving process the existing vault is less likely to be damaged. Tests and demo scripts are not in the primary request path in Figure 2 since they are not actually called when a user takes an action through the browser from start to finish. However, they still directly call the storage and crypto functions, and since the demo only ever is run with dummy data, no actual passwords are at risk.

```mermaid
flowchart TD
    UI["Browser UI (index.html and app.js)<br/>Vault Manager View — Behind the Curtain (Crypto Inspector) View"]

    subgraph Backend["Python Backend (Flask App, 127.0.0.1 only)"]
        Web["Flask Web Application (web/app.py)<br/>Receives localhost HTTP JSON requests (127.0.0.1 only) and routes actions"]
        Gen["Generator (cli/generator.py)<br/>Makes random passwords with secrets and checks password strength"]
        Sess["Session (vault/auth.py)<br/>VaultSession holds key in memory, locks after 300s inactivity, adds, edits, deletes, and rekeys entries"]
        Demos["Demo Scripts (demos/)<br/>Debug pipeline, salt isolation, tamper test, guessing rate, benchmark (dummy data only)"]
        Stor["Storage Module (vault/storage.py)<br/>Reads and writes .vault JSON, validates header, atomic .tmp write"]
        Cryp["Crypto Module (vault/crypto.py)<br/>PBKDF2-HMAC-SHA256 (600k it.), AES-256-GCM encrypt/decrypt, 16B salt, 12B nonce, TamperDetectedError"]

        Web -->|uses| Gen
        Web --> Sess
        Web -->|dummy labs| Demos
        Sess --> Stor
        Sess --> Cryp
        Demos --> Stor
        Demos --> Cryp
        Stor <--> Cryp
    end

    Disk["Vault File on Disk (.vault)<br/>JSON envelope in vaults/ folder holding plaintext header (salt, nonce) and encrypted entries"]

    UI <-->|"localhost HTTP JSON requests and responses"| Web
    Stor <--> Disk
```

*Fig. 2. Module architecture of the password manager.*

##### C. Data Storage / File Format

The final section of the design determines how the vaults are stored on disk. Rather than being stored in a database or across multiple files, every vault is stored in a single JSON file named with the `.vault` extension. All of these files are stored in the `vaults` folder. The file has a header and encrypted body. The header holds the values to open the vault again and it is not secret so it is stored in plain text. The body holds all the saved logins in encrypted form. The JSON will have the `version` field that gives the version of the file format. It will have the `kdf` field which names the key derivation method. One field is an `iterations` number which determines how many times to iterate PBKDF2 to get the same key the next time. A `salt` is also included as a 16 byte field that remains the same until the user changes their master password. The following field is a `nonce`, a 12 byte field that is used to encrypt the data. Every time the user saves the vault, a new nonce is generated making this field different every time the vault is saved without ever being reused. Finally, there is a `ciphertext` field which includes all encrypted data followed by a 16 byte authentication tag. The binary values are stored as base64 text so they can be kept in the JSON file. The master password, the key, and a hash of the master password are not stored in that file.

The `ciphertext` field holds the encrypted vault data. Once decrypted the data is organized in a list named `entries`. This list contains multiple items (empty for a new vault) where each has a random ID, the name of the website, the username, password, whether or not the user added any notes, and finally, when the item was created. When an entry is edited the time of the last update gets added. When a vault is saved, we first decrypt the old vault to check the master password and ensure that the file has not changed. The program keeps the same salt unless the master password has been changed, makes a new nonce, and encrypts all entries again. It then writes the result into a temporary file with permissions that allow only the owner to read and write. It forces the data onto the disk and replaces the old vault with the temporary file. If the program stops in the middle of a save the old vault will still be intact.

Before changing the password the program must first unlock the vault using the old password. Changing the master password is much like doing a normal save except that we first generate a new salt and use it together with the new password to derive the key. Salt is simply some random data that helps make sure our key is unique for every vault even if two vaults use the same password. Once we have the new key we re-encrypt everything using a new random nonce. Just like a normal save this process is done in a careful way so that if the program fails in the middle the old file will still be intact. Before using a salt, nonce or key we validate that the salt is 16 bytes long, the nonce is 12 bytes long, that the iteration count is a positive integer, the version is `1`, the `kdf` name is the expected one, the ciphertext is at least 16 bytes long, and that the base64 data is actually base64 encoded data. If any of these validation steps fail or if the authentication tag does not match we simply reject the file.

---

#### IV. Implementation Details and Challenges

##### A. Core Cryptographic Engine

In `vault/crypto.py`, we have defined the following as global constants:

* `KEY_LENGTH = 32` [2]
* `NONCE_LENGTH = 12` [4]
* `SALT_LENGTH = 16` [3]
* `KDF_ITERATIONS = 600_000` [6]

With these global constraints, we also verify that all these arguments passed to cryptographic functions are valid prior to use. Both `derive_key` and `decrypt_payload` verify that the key length is exactly 32 bytes, `decrypt_payload` also verifies that the nonce length is exactly 12 bytes, and `derive_key` verifies that both the salt and master password are at least 16 bytes long. Furthermore, we have directly used `os.urandom(12)` within the `generate_nonce` function rather than allowing the user to pass in their own nonce to ensure that no developer error can result in the same key being used with the same nonce [4]. Using `pyca/cryptography`, `AESGCM.encrypt` yields a ciphertext that is automatically appended with a 16-byte authentication tag at the end. `AESGCM.decrypt` returns the plaintext after verifying that the authentication tag is valid [4]. Otherwise, an `InvalidTag` error would be raised in `pyca`, but we have changed this to a `TamperDetectedError` in order to handle both errors such as incorrect password and corrupted file the same in higher levels without exposing partial plaintext.

##### B. Safe Storage and Atomic File Updates

One of the most dangerous errors possible in a password manager that uses files is if the computer crashes or the power is lost during an update to the vault file. By opening the existing `.vault` file in write mode and changing or editing it before successfully writing the updated data, users could potentially permanently lose their stored passwords. In order to prevent this type of file corruption in `write_vault_file` in `vault/storage.py`, we used an atomic write technique. First, we create a temporary file named with the `.tmp` extension as a sibling to the vault file and write the full JSON file to that file. Next, we flush and `os.fsync` to ensure that the data stored in memory is written to the disk by the operating system. Furthermore, we ensure that the file can only be read and written by the owner. Finally, we call `os.replace(tmp_path, path)` which performs a single-step replacement of the actual vault path with the temporary file within the filesystem. If an error occurs before this step is completed, the exception handler will remove the temporary `.tmp` file, but the original vault will remain intact.

Lastly, `save_vault` in `vault/storage.py` does not simply overwrite a vault file. Before saving a new list of passwords, we first read the header from the existing file and decrypt its ciphertext using `decrypt_payload` based on the derived key, ensuring that no one can accidentally overwrite an already tampered file or overwrite the vault using the wrong password.

##### C. Session Management, Auto-Lock, and Password Rotation

Currently, two key derivations per UI update or search would be unnecessarily time-consuming for the user. To fix this, in `vault/auth.py`, we have implemented a mutable Python `bytearray` to store the 32-byte key which is the secret key only when the vault is open. When using `VaultSession` to both write to and read from the vault, data is still retrieved from the on-disk `.vault` file using the same salt as the current session to verify that the AES-GCM tag is valid. Additionally, every time data is written to the vault, a new 12-byte nonce is created.

Additionally, `VaultSession` also tracks a monotonic timer for the last action the user took to ensure that the secret key isn't lingering in memory for too long. If the user has not used the vault longer than their configured timeout which is 300 seconds, then calling `checkunlocked` will automatically call `clearkey`, raising a `SessionLockedError`. In `clearkey`, all bytes in the `bytearray` will be set to `0` and the object will be destroyed. Whenever `change_master_password` is called to update the master password, all existing passwords are first read and verified using the old password. A new 16-byte salt is generated through calling `generate_salt()`, a new 256-bit key is derived using the new password and new salt, all saved passwords are encrypted using a new 12-byte nonce, and the resulting file is saved using the same `.tmp`-to-`os.replace` approach described above. Due to the rotation of the salt, even if a past version of the vault is stolen, that pre-computed data will not be able to be reused on the new vault [3].

##### D. Password Generation and Strength Checking

While we primarily focused on the vault and the cryptographic validation, we also included a basic password generator and strength checker in `cli/generator.py`. Many new users might think to use Python's `random` library to generate passwords. However, this library was originally created for use in games or simulations rather than secure applications, leading to the possibility of prediction if someone can see enough values. Instead, `generate_password` uses Python's `secrets` library to draw data from the operating system's secure random generator to ensure diversity. To ensure diversity, `generate_password` ensures that the generated password is at least 12 characters long and includes at least one character from each of the following four categories: lowercase letters, uppercase letters, numbers, and symbols. Finally, remaining characters are randomly chosen from the previously listed combined characters and shuffled using `secrets.SystemRandom()`. Furthermore, `check_strength` determines whether a password is weak, okay, or strong based on its length, diversity across the four categories listed above, and whether it contains repeated characters.

```mermaid
flowchart TD
    S1["1. OS CSPRNG (secrets) – Cryptographically secure entropy source"]
    S2["2. Guaranteed Diversity – Pick ≥ 1 char from lower, upper, digits, symbols"]
    S3["3. Pad & Shuffle – Fill to ≥ 12 chars (default 20), shuffle via SystemRandom"]
    S4["4. check_strength() – Evaluate length, 4-group variety, repetition → weak / okay / strong"]

    S1 --> S2 --> S3 --> S4
```

*Fig. 3. Password generation and strength evaluation pipeline in `cli/generator.py`.*

---

#### V. Testing and Performance Evaluation

##### A. Testing Environment

Using our testing environment, automated testing, benchmarking, and live testing using a browser were performed. Moreover, `pyca/cryptography`, `Flask`, and `pyperclip` were installed locally. These were all tested and performed using a browser.

##### B. Automated Test Suite and Functional Verification

We created fifteen automated tests across three files:

1. `tests/test_crypto.py` (6 tests): This tested whether PBKDF2 key generation was deterministic given a fixed salt, whether different salts resulted in different 32-byte keys, whether there were successful AES-256-GCM encryption/decryption round trips, whether new nonces were generated with each function call, whether a wrong key resulted in a `TamperDetectedError` during decryption, and whether tampering with a single bit of the ciphertext resulted in a `TamperDetectedError`.
2. `tests/test_storage.py` (8 tests): This tested and checked against various small details and quirks in the program. It checked whether an empty vault could be created and whether it would protect against saving over the same file. It also tested whether the salt was maintained while new nonces were generated during multiple saves, and whether a vault could be prevented from being saved using a wrong password. We also made sure to check whether incorrect JSON headers or ciphertexts were detected, and whether changing the master password resulted in both the salt and passwords being rotated. We also ensured that `VaultSession` successfully added, searched, updated, deleted, and auto-locked due to inactivity after reaching the timeout, and that password generation and strength checks were correctly performed.
3. `tests/test_web.py` (1 end-to-end test): Using Flask's test client within a temporary, isolated directory, this conducted testing of rendering the home page, creating and unlocking a vault, adding a password, searching, updating a password, viewing the raw JSON `.vault` file, changing the master password, deleting a password, locking the vault, rejecting the locked user attempting to access via HTTP 401, rejecting using the wrong password via HTTP 403, successfully unlocking using the new password, and calling all of the demo API requests.

After our final edit, executing `python -m pytest -v` resulted in all 15 tests passing in only 3.28 seconds, with no skipped or failed tests. Furthermore, live testing in a browser also showed that there were no JavaScript console errors during testing of creating, adding, editing, generating, viewing the raw file, and all of the demo functionality behind the curtain.

##### C. Performance Benchmarks

In order to create a useful program, we must instill a balance between hardened security without overlapping with the user experience. In order to demonstrate this overall balance between security and user experience, `demos/benchmark.py` tested 5 repetitions of performing 600,000 iteration PBKDF2-HMAC-SHA256 key generation and 50 repetitions of encrypting and decrypting a 1,233-byte JSON file representing 10 total saved passwords. Table II below contains the measured time.

**Table II: Measured Performance of VaultGuard Cryptographic Operations (1,233-Byte Payload)**

| Operation | Rounds | Average Time | Minimum Time | Maximum Time |
|---|---|---|---|---|
| PBKDF2-HMAC-SHA256 (600,000 it.) | 5 | 86.18 ms | 80.71 ms | 92.73 ms |
| AES-256-GCM Encrypt | 50 | 0.0209 ms | - | - |
| AES-256-GCM Decrypt & Verify | 50 | 0.0060 ms | - | - |

As shown in this data, we have successfully achieved one of the most important aspects of any password manager in general. While key generation is intentionally slowed to around 86 milliseconds to discourage anyone from guessing the password offline, estimated around 12.91 guesses per second based on 600,000 iterations, users will only experience a tenth of a second pause upon unlocking the vault once. Additionally, after unlocking, both encrypting and decrypting the complete list of passwords using AES-256-GCM takes less than a millisecond, making adding, editing, and saving essentially instantaneous.

```text
Average Execution Time (ms, log scale)
PBKDF2 (600k it.)  | ████████████████████████████████████████  86.18 ms
AES-GCM Encrypt    | █                                          0.0209 ms
AES-GCM Decrypt    | ▏                                          0.0060 ms
```

*Fig. 4. Timing comparison contrasting PBKDF2 key derivation latency (86.18 ms) against AES-256-GCM encryption (0.0209 ms) and decryption (0.0060 ms).*

---

#### VI. Conclusions and Future Work

##### A. Summary of Findings

In conclusion, when utilizing a password manager such as VaultGuard, it can secure user information by using AES-256-GCM to secure the data and PBKDF2 to create the encryption key. First, the master password is converted into a 256 bit key through PBKDF2-HMAC-SHA256 with a random 16 byte salt and 600,000 iterations. With 600,000 iterations, guessing takes a long time and due to the salt, every vault gets a different key meaning the attacker needs to brute force for each vault separately. After creating the key, a new 12 byte nonce is used every time the user saves to encrypt the vault using AES-256-GCM. Finally, each encrypted vault comes with a 16 byte authentication tag that gets verified before revealing any data. Due to this authentication, if the encrypted data is corrupted, changed, or the wrong password is used, it will be rejected with the same error message and no data would be visible to the attacker. A vault file with a damaged header is also rejected but comes with a different message. Lastly, there is an atomic file replacement to ensure no data loss due to crashes or losing power when changing a master password or saving.

We tested VaultGuard in three different ways. First, all fifteen automated tests were passed. These automated tests were done to test key derivation, encryption round trips, nonce freshness, tamper detection, storage, automatic locking during a session, rotating the master password, and going through the entire API workflow. Second, benchmarks were created to demonstrate how this would impact usability. On average, key derivation took around 86 ms, meaning there was a slight wait when accessing the vault as it would be the cost for attackers trying to brute force the password. After accessing the vault, both encryption and decryption take less than a millisecond meaning that users will feel that they can instantly add, edit, and save items to the vault. Lastly, only dummy data is used to complete the five demonstration tools to prove each security claim without exposing any actual sensitive information. Overall, based on this test, VaultGuard successfully demonstrates effectiveness against tampering and makes offline theft slow, but also remains practical and speedy for daily use.

##### B. Limitations

One limitation of VaultGuard is that it does not secure itself against malware or someone being able to use the computer while accessing the vault since it both displays passwords and uses the key to function. Another limitation is that while PBKDF2 makes it difficult to guess the password, ultimately if individuals use a weak password, attackers will still be able to discover it.

##### C. Future Work

In the future, several enhancements could be implemented. The first would be to switch to a memory hard key derivation function such as Argon2id, which would ultimately make it harder for attackers to guess the password even when using specialized or GPU tools, further securing weak passwords. Another future enhancement would be to add a second factor like a hardware token or key file to ensure that even if the vault file was stolen and the password was guessed, individuals still would not be able to access it. Lastly, one final enhancement would be to add secure syncing across devices.

---

#### References

1. W. Stallings, *Cryptography and Network Security: Principles and Practice*, 8th ed. Hoboken, NJ, USA: Pearson, 2017.
2. National Institute of Standards and Technology (NIST), "Advanced Encryption Standard (AES)," Federal Information Processing Standards Publication 197 (FIPS 197), Nov. 2001.
3. M. S. Turan, E. Barker, W. Burr, and L. Chen, "Recommendation for Password-Based Key Derivation, Part 1: Storage Applications," National Institute of Standards and Technology (NIST), Special Publication 800-132, Dec. 2010.
4. M. Dworkin, "Recommendation for Block Cipher Modes of Operation: Galois/Counter Mode (GCM) and GMAC," National Institute of Standards and Technology (NIST), Special Publication 800-38D, Nov. 2007.
5. H. Krawczyk, M. Bellare, and R. Canetti, "HMAC: Keyed-Hashing for Message Authentication," Internet Engineering Task Force (IETF), RFC 2104, Feb. 1997.
6. OWASP Foundation, "Password Storage Cheat Sheet," OWASP Cheat Sheet Series. [Online]. Available: https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html
7. K. Moriarty, B. Kaliski, and A. Rusch, "PKCS #5: Password-based cryptography specification version 2.1," Internet Eng. Task Force, RFC 8018, Jan. 2017.
8. M. Dworkin, "Recommendation for block cipher modes of operation: Methods and techniques," NIST, Gaithersburg, MD, USA, Spec. Publ. 800-38A, Dec. 2001.
9. D. McGrew, "An interface and algorithms for authenticated encryption," Internet Eng. Task Force, RFC 5116, Jan. 2008.

**Code Repository:** https://github.com/R4Y3D/vaultguard

---

#### Appendix A: Screenshots

* **Fig. 5.** VaultGuard unlock and vault creation screen.
* **Fig. 6.** VaultGuard consumer Vault workspace showing filters, health rating, and 15-second clipboard auto-clear countdown.
* **Fig. 7.** VaultGuard password generator modal using Python's `secrets` module.
* **Fig. 8.** Behind the Curtain cryptography inspector and raw encrypted vault inspection.
* **Fig. 9.** Salt isolation demonstration proving distinct derived 256-bit keys across two vaults with identical dummy passwords.
* **Fig. 10.** Single-byte tamper detection rejecting an altered ciphertext prior to displaying plaintext.

</details>
