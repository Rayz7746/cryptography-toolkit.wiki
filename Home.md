# CSCI181 - Cryptography Function Collection

This repository is a collection of cryptographic algorithms and techniques implemented in Python. The code includes classic ciphers, cryptanalysis techniques, and modern cryptographic algorithms.

## Repository Structure

- **0_tools/**: Utility functions used across different modules
  
  - `de.py`: Collection of a variety of functions like common utility functions for character manipulation and text handling

- [**1_Vigenere_and_Substitution/**](Vigenere): Classical cipher implementations
  
  - `vigenere.py`: Implementation of the Vigenère cipher
  - `substitution.py`: Implementation of substitution cipher and its cryptanalysis
  - `kasiski_distance.py`: Kasiski examination for determining Vigenère key length
  - `kasiski_frequency.py`: Frequency analysis for breaking Vigenère ciphers

<!-- - **2_Big_O_and_Algorithm/**: (??) -->


- [**3_RC4_BlockCipher/**](RC4): Stream and block cipher implementations
  
  - `rc4.py`: Core implementation of the RC4 stream cipher algorithm
  - `rc4_encryption.py`: Wrapper for the core RC4 implementation with various encoding formats
  - `keystream_generator.py`: Specialized tool for analyzing RC4 keystreams
  - `decipher_application.py`: Application demonstrating RC4 decryption

## Wiki Pages

- [Vigenère Cipher](Vigenere): Details on the Vigenère cipher implementation and cryptanalysis

- [RC4 Stream Cipher](RC4): Details on the RC4 stream cipher implementation and applications
  
  <!-- - [Cryptanalysis Techniques](Cryptanalysis.md): Overview of cryptanalysis methods used in this repository -->

## Getting Started

All modules can be run directly using Python 3. Most modules expect input files in the same directory as the script.

## License

This project is licensed under the MIT License - see the LICENSE file for details.