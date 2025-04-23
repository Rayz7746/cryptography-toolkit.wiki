# CSCI181 - Cryptography Function Collection

This repository is a collection of cryptographic algorithms and techniques implemented in Python. The code includes classic ciphers, cryptanalysis techniques, and modern cryptographic algorithms.

## Repository Structure

- **0_tools/**: Utility functions used across different modules
  
  - `de.py`: Common utility functions for character manipulation and text handling

- [**1_Vigenere_and_Substitution/**](Vigenere): Classical cipher implementations
  
  - `vigenere.py`: Implementation of the Vigenère cipher
  - `substitution.py`: Implementation of substitution cipher and its cryptanalysis
  - `kasiski_distance.py`: Kasiski examination for determining Vigenère key length
  - `kasiski_frequency.py`: Frequency analysis for breaking Vigenère ciphers

- **3_RC4_BlockCipher/**: Stream and block cipher implementations
  
  - `q1a.py`: RC4 stream cipher implementation
  - `q1b.py`: Application of RC4 with character-based encoding
  - `q1c_d.py`: RC4 implementation with binary operations

## Wiki Pages

- [Vigenère Cipher](Vigenere): Details on the Vigenère cipher implementation and cryptanalysis
  
  <!-- - [Cryptanalysis Techniques](Cryptanalysis.md): Overview of cryptanalysis methods used in this repository -->

## Getting Started

All modules can be run directly using Python 3. Most modules expect input files in the same directory as the script.

## License

This project is licensed under the MIT License - see the LICENSE file for details.