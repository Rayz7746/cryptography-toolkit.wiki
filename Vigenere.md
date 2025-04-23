# Vigenère and Substitution Ciphers

This folder contains implementations of classical cryptographic methods, focusing on the Vigenère cipher and monoalphabetic substitution cipher.

## Contents

### Vigenère Cipher

**`vigenere.py`**

* Complete implementation of the Vigenère cipher
* Features:
  * Encryption: Maps plaintext letters by shifting according to keyword
  * Decryption: Reverses the encryption process
  * Automatic processing of multiple text/key pairs
  * File handling for input and output

### Cryptanalysis Tools

**`kasiski_distance.py`**

* Implements the Kasiski examination technique
* Identifies repeated trigrams (3-letter sequences) in ciphertext
* Calculates distances between repetitions to determine key length
* Outputs analysis showing that most distances are multiples of 5 (suggesting key length of 5)

**`kasiski_frequency.py`**

* Frequency analysis tool for Vigenère cryptanalysis
* Splits ciphertext into streams based on key length position
* Counts letter frequencies in each stream
* Helps determine the actual encryption key by comparing to standard English frequencies

### Substitution Cipher

**`substitution.py`**

* Implementation of a monoalphabetic substitution cipher decoder
* Features:
  * Frequency analysis for single letters
  * Analysis of bigrams (2-letter combinations) and trigrams (3-letter combinations)
  * Character mapping for decryption
  * Example decryption with explanation

### Sample Files

* **`kasiski.txt`**: Sample ciphertext for Kasiski examination
* **`sub-text.txt`**: Encrypted text for substitution cipher analysis
* **`vig-cipher.txt`**: Contains ciphertext/key pairs for Vigenère decryption
* **`vig-plain.txt`**: Contains plaintext/key pairs for Vigenère encryption
* **`vig-result-example.txt`**: Example output from the Vigenère cipher

## Usage

### Vigenère Cipher

To encrypt plaintext:

1. Add pairs of plaintext and keys to `vig-plain.txt` (alternating lines)
2. Run `vigenere.py`
3. The program outputs encrypted text for each pair

To decrypt ciphertext:

1. Add pairs of ciphertext and keys to `vig-cipher.txt` (alternating lines)
2. Run `vigenere.py`
3. The program outputs decrypted text for each pair

### Breaking Vigenère Cipher

The process uses two steps:

1. Run `kasiski_distance.py` to identify potential key length
2. Run `kasiski_frequency.py` to analyze letter distributions and determine the actual key
3. Use the discovered key with `vigenere.py` to decrypt the message

### Substitution Cipher

To decrypt a substitution cipher:

1. Place encrypted text in `sub-text.txt`
2. Run `substitution.py`
3. Analyze frequency distributions
4. Adjust character mapping in the code as needed
5. The program outputs the decrypted text

## Technical Details

The Vigenère cipher is a polyalphabetic substitution cipher that uses a keyword to determine shifting values. For encryption, each letter of the plaintext is shifted by the corresponding letter in the keyword (repeating the keyword as needed).

The substitution cipher replaces each letter of the plaintext with a different letter, consistently throughout the entire message. It relies on a fixed substitution alphabet.

Both implementations include detailed comments and documentation explaining the algorithms and techniques used.