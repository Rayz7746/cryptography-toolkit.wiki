# RC4 and Block Cipher Implementations

This folder contains implementations of the RC4 stream cipher and related cryptographic methods, focusing on both standard RC4 and block cipher applications.

## Contents

### RC4 Cipher

**`rc4.py`**

* Core implementation of the RC4 stream cipher algorithm
* Features:
  * Key Scheduling Algorithm (KSA) for initialization
  * Pseudo-Random Generation Algorithm (PRGA) for keystream generation
  * Byte-level processing for encryption/decryption
  * Support for variable key lengths

### RC4 Applications

**`rc4_encryption.py`**

* Wrapper for the core RC4 implementation
* Features:
  * String and binary data encryption/decryption
  * Support for various encoding formats
  * Error handling and input validation
  * Example usage patterns

**`keystream_generator.py`**

* Specialized tool for analyzing RC4 keystreams
* Features:
  * Generation of keystreams with specified lengths
  * Statistical analysis of keystream properties
  * Visualization of keystream distribution
  * Debugging tools for RC4 implementation

**`decipher_application.py`**

* Application demonstrating RC4 decryption
* Features:
  * File-based decryption functionality
  * Support for various input formats
  * Automatic key testing capabilities
  * Performance metrics for decryption operations

## Usage

### RC4 Encryption

To encrypt data using RC4:

1. Import the RC4 module in your Python script
2. Create an instance with your chosen key
3. Call the encrypt method with your plaintext
4. The function returns the encrypted data

```python
from rc4 import RC4

# Initialize with key
cipher = RC4("YourSecretKey")

# Encrypt data
encrypted = cipher.encrypt("Your plaintext message")
print(encrypted)
```

### RC4 Decryption

To decrypt RC4-encrypted data:

1. Initialize the RC4 object with the same key used for encryption
2. Call the decrypt method with the ciphertext
3. The original plaintext is returned

```python
from rc4 import RC4

# Initialize with the same key used for encryption
cipher = RC4("YourSecretKey")

# Decrypt data
decrypted = cipher.decrypt(encrypted_data)
print(decrypted)
```


### Keystream Analysis

To analyze RC4 keystream properties:
1. Run `keystream_generator.py` with your desired key
2. Review the statistical output for patterns or anomalies
3. Use the visualization tools to understand keystream distribution

### Decipher Application

To use the decryption application:
1. Place encrypted files in the same directory as `decipher_application.py`
2. Run `decipher_application.py` with the correct key as command line argument
3. The program outputs the decrypted content

## Technical Details

RC4 (Rivest Cipher 4) is a stream cipher designed by Ron Rivest in 1987. It generates a pseudorandom stream of bits that is combined with plaintext using the XOR operation to produce ciphertext.

### Key features of RC4:
* Variable key length (typically 40-256 bits)
* Based on a 256-element array permutation
* Two phases: Key Scheduling Algorithm (KSA) and Pseudo-Random Generation Algorithm (PRGA)
* Simple and fast implementation in software

While historically popular due to its simplicity and speed, modern applications should be aware of various weaknesses discovered in RC4 over time, particularly related to non-random patterns in the initial output bytes.

The implementation includes detailed comments and documentation explaining the algorithm, techniques used, and potential security considerations.
