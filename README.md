# Password Cracking Labs — JTR & NetworkWalks Tools

Hands-on cybersecurity project completing **Week 3** of the NetworkWalks Cybersecurity & Ethical Hacking training program. The goal: recover the password of an encrypted PDF file using two different approaches, and understand *why* password strength matters.

> **Disclaimer:** This project was performed in a controlled, educational lab environment on a file explicitly provided for practice. Password cracking techniques should only ever be used on systems/files you own or are authorized to test.

---

## Project Overview

| | |
|---|---|
| **Target files** | `My Locked PDF1.pdf`, `My Locked PDF2.pdf`, `My Locked PDF3.pdf` (password-protected) |
| **Module 1** | Password Cracking with John the Ripper (JTR) + Johnny GUI |
| **Module 2** | Password Cracking with NetworkWalks' online Hash Calculator & Password Cracker |
| **Attack type** | Dictionary attack |

**Cracked passwords:**

| File | Password |
|---|---|
| `My Locked PDF1.pdf` | `good-luck` |
| `My Locked PDF2.pdf` | `password1` |
| `My Locked PDF3.pdf` | `1qaz2wsx` |

---

## Background

When a PDF (or ZIP/Office doc) is password-protected, the password itself isn't stored in the file — a **hash** derived from it is. To recover the original password, you:

1. Extract the crackable hash from the protected file (`pdf2john` format: `$pdf$...`)
2. Run that hash through a cracking tool, which hashes each word in a wordlist and compares it against the target hash
3. A match = the plaintext password

This mirrors real-world password auditing, minus the ethics/legal caveats around unauthorized use.

---

## Module 1 — John the Ripper (JTR) + Johnny GUI

**Tools:** [John the Ripper](https://www.openwall.com/john/) (jumbo build) · [Johnny GUI](https://openwall.info/wiki/john/johnny)

**Steps:**
1. Installed John the Ripper (jumbo) and Johnny GUI on Windows.
2. Pointed Johnny at `john.exe` under Settings.
3. For each locked PDF, extracted the hash using an online `pdf2john` hash extractor.
4. Saved each hash (starting with `$pdf$...`) into a `.txt` file.
5. Opened the hash file in Johnny (**Open password file → PASSWD format**).
6. Ran **Start new attack** for each hash.
7. Johnny cracked each hash and returned the plaintext password.
8. Opened each PDF with its recovered password to capture the corresponding flag.

**Screenshot — Johnny with cracked password:**
![Johnny cracked password](screenshots/module1-johnny-cracked.png)

---

## Module 2 — NetworkWalks Hash Calculator + Password Cracker

**Tools:** [NetworkWalks Hash Calculator](https://networkwalks.com/hash-calculator/) · [NetworkWalks Password Cracker](https://networkwalks.com/password-cracker/)


**Steps:**
1. Uploaded each locked PDF to the **Hash Calculator** (PDF tab).
2. Tool extracted a `pdf2john`/hashcat-compatible hash: `$pdf$4*4*128*...` for each file.
3. Copied the full hash value each time.
4. Pasted it into the **Password Cracker**, which hashes each word from a 100-word built-in dictionary and compares it against the target.
5. Tool matched each password within the wordlist and displayed it on screen.
6. Opened each PDF with its recovered password → flag captured.

*(Match rates varied per file — one resolved at 35/100 attempts, another at 91/100, depending on where the correct word fell in the built-in wordlist.)*

**Screenshot — Hash Calculator extracting the PDF hash:**
![Hash Calculator output](screenshots/module2-hash-calculator.png)

**Screenshot — Password Cracker running the dictionary attack (35% match):**
![Password Cracker in progress](screenshots/module2-cracker-running-35.png)

**Screenshot — Password Cracker successful match (91% match):**
![Password Cracker match found](screenshots/module2-cracker-match-91.png)

---

## Key Takeaways

- **Encryption vs. hashing:** encryption is reversible with the right key; hashing is one-way — cracking means *guessing and re-hashing*, not decrypting.
- **Weak passwords fall fast.** `password1` was found in under 100 dictionary attempts — seconds of compute time.
- **Strong passwords matter.** Length + complexity + randomness dramatically increase the search space an attacker has to brute-force.
- Multiple tools (CLI/GUI JTR, browser-based crackers) converge on the same result — the underlying weakness is the password, not the tool.

---

## Flags Captured

![Flag captured](screenshots/flag1.png)
![Flag captured](screenshots/flag2.png)
![Flag captured](screenshots/flag3.png)

---


