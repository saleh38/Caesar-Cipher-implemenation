# Caesar Cipher

This project implements the **Caesar Cipher**, a simple encryption algorithm that shifts each letter in a message by a fixed number of positions in the alphabet.

For example, with a shift of **3**:

* `A` → `D`
* `B` → `E`
* `X` → `A`

The program supports both **encryption** and **decryption**, preserves uppercase and lowercase letters, and leaves spaces, numbers, and punctuation unchanged. It also validates that the shift value is an integer between **1** and **25**.

## Example

Input:

```text
Hello, World!
```

Encrypted (shift = 3):

```text
Khoor, Zruog!
```

Decrypted:

```text
Hello, World!
```
