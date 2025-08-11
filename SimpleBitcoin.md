# SimpleCoin: Minimal UTXO Ledger and Blockchain Simulation

This page documents the simplified Bitcoin-like UTXO ledger implemented in `simplecoin.py`.

## Overview

The `simplecoin.py` module provides an educational simulation of a UTXO-based blockchain:
- Transactions are either coin-creation (minting) or payments
- The ledger validates transactions, tracks unspent outputs (UTXOs), and appends one transaction per block to a linear chain
- Signatures are mocked for teaching purposes (no real cryptography)

The module is intended for learning core concepts, not for production use.

## Key Components

- Coin
  - Represents a single UTXO with fields: (transaction_id, output_index, value, recipient_pubkey)
  - get_id() returns a unique identifier tuple (transaction_id, output_index)
- Transaction (base)
  - Fields: id (assigned by the Ledger), transaction_type ("CreateCoin" or "PayCoin")
  - assign_id(transaction_id) sets the transaction’s ID
- CreateCoinTransaction(Transaction)
  - Creates new coins; has outputs, no inputs, no signatures
  - assign_id propagates the assigned ID and output indices to each output Coin
- PayCoinTransaction(Transaction)
  - Consumes inputs (list of coin IDs), creates outputs (list of Coin), requires signatures
  - assign_id propagates the assigned ID and output indices to outputs
- Block
  - Wraps a single transaction with previous_hash
  - Block “hash” is simplified to the transaction’s ID
- Ledger
  - Maintains the blockchain (list of Blocks), the UTXO set (dict), and next_transaction_id
  - Validates and processes transactions, updates UTXOs, appends blocks
  - Provides convenience methods: create_new_coins, get_balance, get_transaction_history, print_full_state

## Validation Rules

Enforced in Ledger.process_transaction(tx):

1) Inputs must exist and be owned by the signer(s)
2) No double-spending: inputs must be currently unspent
3) Conservation of value: sum(inputs) == sum(outputs)
4) Valid signatures from owners of all consumed coins

CreateCoin transactions are always accepted (trusted authority G).

## Signatures (Mocked)

- verifySignature is a teaching stub that accepts signatures of the form: "sig_for_<pubKey>"
- No real cryptography is performed

Note: In this simulation, signatures conceptually prove ownership of input coins.

## IDs, Blocks, and Chain

- The ledger assigns strictly increasing transaction IDs
- Each block contains exactly one transaction
- The block’s “hash” is the transaction’s ID
- previous_hash stores the prior block’s hash (ID), forming a linear chain

## Public API

- Ledger()
  - Initializes the chain and mints initial coins for demonstration
- Ledger.create_new_coins(value_list, recipient_list) -> bool
  - Mints new coins via a CreateCoin transaction
- Ledger.process_transaction(transaction) -> bool
  - Validates and, if valid, appends the transaction to the chain
- Ledger.get_balance(pubkey) -> float
  - Sums values of all unspent coins owned by pubkey
- Ledger.get_transaction_history() -> list[(tx_id, tx_type)]
  - Returns a compact chain history
- Ledger.print_full_state() -> None
  - Prints chain, UTXO set, balances, and history

## Implementation Details

- UTXO Set
  - Dict keyed by coin_id -> Coin, enabling O(1) unspent lookups and updates
- Input Resolution
  - Inputs are first checked in the UTXO set
  - If not present, the chain is scanned to ensure the coin once existed (helps with clear error messages)
- Output Assignment
  - When a transaction receives an ID, each output Coin is updated with (transaction_id, output_index)
- Chain Updates
  - On acceptance, a new Block is created and appended
  - Spent inputs are removed from UTXO set; new outputs are inserted

## Complexity Notes

Let:
- k = number of inputs
- o = number of outputs
- L = number of blocks in the chain

- UTXO membership checks and updates: average O(1) per coin
- If an input isn’t in the UTXO set, chain scanning is worst-case O(L · avg_outputs_per_tx)
- Overall PayCoin validation: O(k + o + potential chain-scan)

CreateCoin processing is O(o).

## Example Usage

```python
from e:\documents\cryptography-toolkit\6_bitcoin\simplecoin import Ledger, Coin, PayCoinTransaction

# Initialize ledger (mints initial coins to Alice and Bob)
ledger = Ledger()

# Check initial balances
print("Alice:", ledger.get_balance("Alice_pubkey"))
print("Bob:", ledger.get_balance("Bob_pubkey"))

# Mint new coins (by G)
ledger.create_new_coins([5.0, 7.5], ["Alice_pubkey", "Carol_pubkey"])

# Prepare a payment from Alice to Bob using one of Alice’s unspent coins
# 1) Find an Alice coin in the UTXO set
alice_utxos = [cid for cid, c in ledger.unspent_coins.items() if c.recipient_pubkey == "Alice_pubkey"]
input_id = alice_utxos[0]

# 2) Create outputs of equal total value (no change for simplicity)
input_value = ledger.unspent_coins[input_id].value
outputs = [Coin(None, 0, input_value, "Bob_pubkey")]

# 3) Signature (mock): "sig_for_<pubKey>"
signatures = ["sig_for_Alice_pubkey"]

tx = PayCoinTransaction(inputs=[input_id], outputs=outputs, signatures=signatures)
ledger.process_transaction(tx)

print("Alice:", ledger.get_balance("Alice_pubkey"))
print("Bob:", ledger.get_balance("Bob_pubkey"))
```

## Debug Utilities

- print_full_state() prints:
  - Blocks and their transactions
  - Current UTXO set
  - Per-owner balances
  - Compact transaction history

## Simplifications and Educational Scope

- No networking, mining, consensus, or PoW
- One transaction per block
- No timestamps, no Merkle trees
- Signatures are mocked; no hashing or real signature verification

## Known Limitations

- Signature API mismatch
  - verifySignature is defined as verifySignature(pubKey, message, signature) but is called with two arguments in validation
  - Quick fix options:
    - Change the function signature to verifySignature(pubKey, signature) and ignore message, or
    - Update calls to pass a message (e.g., the serialized transaction) and keep the 3-arg signature
- Chain scan overhead
  - Looking up historical outputs by scanning the entire chain is linear in chain size