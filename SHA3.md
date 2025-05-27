# SHA-3 (Secure Hash Algorithm 3) Implementation

This folder contains implementations of the SHA-3 hash algorithm, focusing on the core transformations and state processing that make up the Keccak-based hash function adopted as the FIPS 202 standard.

## Contents

### Core SHA-3 Implementation

**`f_function.py`**

* Complete implementation of the SHA-3 f-function algorithm
* Features:
  * Five core transformations (θ, ρ, π, χ, ι)
  * State array conversion between 1D and 3D representations
  * Full 24-round permutation process
  * Configurable state handling for different hash lengths

### State Array Conversion

**`sha3_state_conversion.py`**

* Utility functions for SHA-3 state manipulation
* Features:
  * Conversion from 1D linear array to 3D state array (5×5×64)
  * Conversion from 3D state array back to linear format
  * Proper indexing for the SHA-3 state structure

### Iota Transformation

**`iota.py`**

* Dedicated implementation of the ι (iota) transformation
* Features:
  * 24 round constants defined in hexadecimal
  * Bit-level operations for the round constant application
  * XOR operations for state modification
  * Visual representation of affected bit positions

### Test Harness

**`test.py`**

* Comprehensive test script for SHA-3 validation
* Features:
  * Individual tests for each transformation (θ, ρ, π, χ)
  * Complete F-function testing with all 24 rounds
  * Verification against expected output values
  * Extraction of specific state bits for validation

### Sample Files

* **`sha3in.txt`**: Input test vector for SHA-3 processing (1600 bits)

## Usage

### Basic SHA-3 Processing

To process data through the SHA-3 function:

1. Place input data (1600 bits) in `sha3in.txt` 
2. Run `f_function.py` to initialize the SHA3 instance
3. The program processes data through all transformations
4. Results are output after completing 24 rounds

### Testing Individual Transformations

To test specific transformations of the SHA-3 algorithm:

1. Load input data from `sha3in.txt`
2. Initialize SHA3 instance with the data
3. Test individual transformations (theta, rho, pi, chi, iota)
4. Verify results against expected values

### Running the Complete Process

To execute the full SHA-3 algorithm:

1. Ensure `sha3in.txt` is in the same directory as the scripts
2. Run `test.py` to validate each transformation step
3. The program processes data through all 24 rounds
4. Output shows verification of the complete hashing process

## Technical Details

SHA-3 (Secure Hash Algorithm 3) is based on the Keccak algorithm, which won NIST's hash function competition in 2012. Unlike its predecessors (SHA-1, SHA-2), SHA-3 uses the sponge construction method.

The algorithm uses a 3D state array of dimensions 5×5×64 (1600 bits total) and applies five transformations sequentially: θ (theta) for column mixing, ρ (rho) for rotation, π (pi) for permutation, χ (chi) for non-linear operations, and ι (iota) for symmetry breaking. Each complete round applies all five transformations, with 24 rounds total providing strong cryptographic security.

SHA-3 provides strong resistance against various cryptographic attacks and serves as a drop-in replacement for applications using older SHA functions that may be vulnerable to collision attacks.
