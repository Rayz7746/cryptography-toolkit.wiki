# CSCI181 - Cryptography Function Collection

This repository is a collection of cryptographic algorithms and techniques implemented in Python. The code includes classic ciphers, cryptanalysis techniques, and modern cryptographic algorithms.

## Repository Structure

- **0_tools/**: Utility functions and cryptographic implementations

  - `de.py`: Collection of utility functions for character manipulation and text handling and other strange functions
  
  - `3_rc4.py`: Implementation of the RC4 stream cipher algorithm with configurable parameters
  
  - `4_sha3.py`: Implementation of the SHA3 (Keccak) cryptographic hash function with all core transformation operations

> Most files are copied from folder so be sure to check other page of wiki to know the feature of class

- [**1_Vigenere_and_Substitution/**](Vigenere): Classical cipher implementations
  
  - `vigenere.py`: Implementation of the Vigenère cipher
  - `substitution.py`: Implementation of substitution cipher and its cryptanalysis
  - `kasiski_distance.py`: Kasiski examination for determining Vigenère key length
  - `kasiski_frequency.py`: Frequency analysis for breaking Vigenère ciphers

- [**2_Big_O_and_Algorithm/**](Algorithm): Implementations of binary and modular arithmetic operations

  - `algorithm.py`: Library of binary arithmetic and modular operations with time complexity analysis

- [**3_RC4_BlockCipher/**](RC4): Stream and block cipher implementations
  
  - `rc4.py`: Core implementation of the RC4 stream cipher algorithm
  - `rc4_encryption.py`: Wrapper for the core RC4 implementation with various encoding formats
  - `keystream_generator.py`: Specialized tool for analyzing RC4 keystreams
  - `decipher_application.py`: Application demonstrating RC4 decryption

- [**4_SHA3/**](SHA3): SHA-3 cryptographic hash function implementation

<!-- - [**5_PaddingOracle/**] -->

- [**6_bitcoin/**](SimpleBitcoin): A minimal Bitcoin-like UTXO ledger simulation using Python
  
  - `f_function.py`: Complete implementation of the SHA-3 hash function with all five transformation steps
  - `sha3_state_conversion.py`: Conversion utilities between linear arrays and 3D state arrays
  - `iota.py`: Implementation of the SHA-3 iota transformation step
  - `test.py`: Test script for validating the SHA-3 implementation
  - `sha3in.txt`: Test input data for SHA-3 validation

## Wiki Pages

- [Vigenère Cipher](Vigenere): Details on the Vigenère cipher implementation and cryptanalysis

- [Binary Arithmetic and Modular Operations](Algorithm): Details on binary arithmetic operations, modular arithmetic, and their cryptographic applications

- [RC4 Stream Cipher](RC4): Details on the RC4 stream cipher implementation and applications
  
- [SHA-3 Hash Algorithm](SHA3): Details on the SHA-3 hash function implementation and core transformations

- [Simple BitCoin Simulation](SimpleBitcoin): Details on a minimal Bitcoin-like UTXO ledger simulation (simplecoin.py), including transactions, validation rules, mocked signatures, and example usage


  <!-- - [Cryptanalysis Techniques](Cryptanalysis.md): Overview of cryptanalysis methods used in this repository -->
  <!-- planned for futre 0_tools -->

## Getting Started

All modules can be run directly using Python 3. Most modules expect input files in the same directory as the script.

## License

This project is licensed under the MIT License - see the LICENSE file for details.