# Binary Arithmetic and Modular Operations

This page documents the binary arithmetic and modular operations library found in `algorithm.py`.

## Overview

The `algorithm.py` file implements a comprehensive toolkit for binary number manipulation and modular arithmetic, primarily for applications in cryptography and number theory. All functions operate on binary numbers represented as strings.

## Key Features

### Binary Arithmetic Operations

- `binary_addition`: Adds two binary numbers (O(n) complexity)
- `binary_subtraction`: Subtracts one binary number from another (O(n) complexity)
- `binary_multiplication`: Multiplies two binary numbers (O(n²) complexity)
- `binary_division`: Divides binary numbers, returning quotient and remainder (O(n²) complexity)

### Modular Arithmetic Operations

- `modular_addition`: Calculates (a + b) % modulus (O(n) complexity)
- `modular_subtraction`: Calculates (a - b) % modulus (O(n) complexity)
- `modular_multiplication`: Calculates (a * b) % modulus (O(n²) complexity)
- `modular_exponentiation`: Calculates (base^exponent) % modulus efficiently using square-and-multiply algorithm (O(n³) complexity)
- `modular_inverse`: Finds the modular multiplicative inverse using Extended Euclidean Algorithm (O(n³) complexity)

### Number Theory Utilities

- `extended_gcd`: Extended Euclidean Algorithm to find GCD and Bézout coefficients
- `recursive_divide`: Helper function implementing recursive binary division algorithm

## Implementation Details

All functions follow a similar pattern:
1. Convert binary string inputs to integers
2. Perform the arithmetic operation
3. Convert result back to binary string
4. Return the binary string result (with '0b' prefix removed)

The implementation includes comprehensive error handling, such as checking for division by zero and non-existent modular inverses.

## Time Complexity Analysis

Each function includes time complexity analysis in two forms:
- In terms of input length (n) - the number of bits in the binary representation
- In terms of the decimal value (N) - using the relationship n = log₂(N)

For example, binary addition has O(n) complexity in terms of binary length, which translates to O(log N) complexity in terms of the decimal value.

## Example Usage

```python
# Binary arithmetic examples
a = "1010"  # 10 in decimal
b = "1100"  # 12 in decimal

sum_result = binary_addition(a, b)  # "10110" (22 in decimal)
diff_result = binary_subtraction(a, b)  # "-10" (-2 in decimal)
prod_result = binary_multiplication(a, b)  # "1111000" (120 in decimal)
quot_result, rem_result = binary_division(b, a)  # "1", "10" (1 remainder 2)

# Modular arithmetic examples
modulus = "10001"  # 17 in decimal

mod_sum = modular_addition(a, b, modulus)  # "101" (5 in decimal, as 22 % 17 = 5)
mod_exp = modular_exponentiation(a, b, modulus)  # "1" (10^12 % 17 = 1)
```

## Applications in Cryptography

These functions form the foundation for many cryptographic operations:

1. The modular exponentiation function is essential for algorithms like RSA and Diffie-Hellman key exchange
2. The modular inverse function is critical for RSA key generation and decryption
3. The extended GCD algorithm is used in key generation and mathematical proofs related to cryptographic security
