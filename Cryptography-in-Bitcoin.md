# Cryptography in Bitcoin

# Intro

What are the key design features of blockchain technology?

What are the cryptographic primitives used in blockchain?

## Cryptographic Hash Functions

A **cryptographic hash function** is a mathematical algorithm that takes input data of any size and produces a fixed-size output, often referred to as a **hash** or **digest**. This hash acts as a digital fingerprint of the data.

**Properties of Hash Functions:**

- **Deterministic:** The same input always yields the same hash.
- **Pre-image Resistant:** It's infeasible to reverse-engineer the input from the hash.
- **Collision Resistant:** It's highly unlikely for two different inputs to produce the same hash.
- **Efficiently Computable:** Quick to compute for any given data.
- **Avalanche Effect:** A small change in input drastically changes the output hash.

**Usage in Blockchain:**

- **Securing Data:** Hash functions ensure data integrity by detecting any alterations.
- **Linking Blocks:** Each block contains the hash of the previous block, forming a chain.

## Asymmetric Cryptography & Digital Signatures

A public key (shared openly) and a private key (kept secret)

- Send secret message:
    - Sender use reciever’s public key to encrypt message, Reciever use private key to decrypt message
- Digital Signatures:
    - Signing Function: Uses the private key to sign a message (transaction).
    - Verification Function: Uses the public key to verify the signature.

**Benefits:**

- **Authenticity:** Confirms the sender's identity.
- **Integrity:** Ensures the data hasn't been tampered with.
- **Non-Repudiation:** The sender cannot deny the transaction.

## The Blockchain Ledger: Immutable and Transparent

## Timestamped Append-Only Logs

Blockchain is essentially a **timestamped append-only ledger**, meaning new transactions (blocks) can only be added sequentially, and once added, they cannot be altered or deleted.

Function in Blockchain:

- Ensures the immutability of the transaction history.
- Provides a chronological order of transactions.

## Bitcoin Block Structure

<img width="309" alt="Screenshot 2024-09-22 at 4 33 00 PM" src="https://github.com/user-attachments/assets/92ac6460-4de4-4e6f-8919-ad1f17e8a1c7">


![18 -Block-Structure-1024x527 copy](https://github.com/user-attachments/assets/f4f457ef-cb70-4fe5-b2d0-81ceabb8700b)


- Block Header
    - Timestamp:
    - Difficulty Target: How difficult it is to mine a block
    - Nonce: A random number used once
    - Merkle Root Hash: The summery of the transactions in the block
        
    <img width="1207" alt="Screenshot 2024-09-22 at 8 36 24 PM" src="https://github.com/user-attachments/assets/42fbda1a-4186-432a-af79-736e8a61396d">
        
- Transactions

## Consensus Mechanism: Proof of Work and Mining

To maintain a consistent and agreed-upon ledger, blockchain relies on a **consensus mechanism**.

### Proof of Work (PoW)

**Proof of Work** is a system where miners solve complex mathematical puzzles to validate transactions and add new blocks to the blockchain.

**Key Points:**

- **Mining Difficulty:** Adjusts to maintain consistent block creation times (e.g., every 10 minutes for Bitcoin).
- **Nonce:** A random number that miners adjust to find a valid hash that meets the network's **difficulty target**.

### Miners and Incentives

**Miners** play a crucial role in securing the network.

- **Role:** Validate transactions and add new blocks.
- **Incentive:** Earn **native currency (Bitcoin)** as a reward.
- **Supply Limit:** Bitcoin has a capped supply of 21 million coins, with rewards halving approximately every four years.

## Network Structure: Nodes and Communication

### Nodes: The Backbone of the Network

- **Full Nodes:** Store the entire blockchain and validate transactions and blocks.
- **Light Nodes:** Store only the block headers for efficiency.

### Peer-to-Peer (P2P) Networking

Blockchain operates on a **peer-to-peer network**, eliminating the need for a central server.

- **Decentralization:** Increases security and reduces single points of failure.
- **Transaction Propagation:** Transactions are broadcasted and validated by multiple nodes.

## Bitcoin Addresses: Receiving Funds Securely

A **Bitcoin address** is derived from a user's public key but goes through additional hashing for enhanced security.

- **Creation:** The public key is hashed twice using SHA-256 and RIPEMD-160 algorithms.
- **Function:** Serves as a secure, shortened identifier for receiving funds.
- **Security:** Additional hashing makes it more resistant to attacks.

## Bitcoin Addresses

Definition: A shorter, hashed version of the public key.

**Function:** Serves as the recipient's address in transactions. (public → bank address, private key → password)

**An address represents a specific type locking script to be placed on some bitcoins.**

補充：locking script (ScriptPubKey) → A ScriptPubKey is often called a locking script because it locks the bitcoin until someone can provide an answer to unlock the bitcoin.

## Bitcoin Address Format

### P2PKH (Pay-to-Public-Key-Hash), Legacy

![http://bitcoinwiki.org/wp-content/uploads/2023/12/700px-BitcoinAddress.png](http://bitcoinwiki.org/wp-content/uploads/2023/12/700px-BitcoinAddress.png)

![https://cdn.prod.website-files.com/5ff21113877dd79ed7913b57/6658a55172c3a1362b3bc5bc_legacy-graph.png](https://cdn.prod.website-files.com/5ff21113877dd79ed7913b57/6658a55172c3a1362b3bc5bc_legacy-graph.png)

### P2WPKH(Pay-to-Witness-Public-Key-Hash), Native SegWit

![https://cdn.prod.website-files.com/5ff21113877dd79ed7913b57/6658a5c28de8a735516a5b30_nativeseg-graph.png](https://cdn.prod.website-files.com/5ff21113877dd79ed7913b57/6658a5c28de8a735516a5b30_nativeseg-graph.png)

### P2SH, P2SH-P2WPKH, and (2SH - P2WSH; Pay-to-Script, Nested SegWit Format

![https://cdn.prod.website-files.com/5ff21113877dd79ed7913b57/6658a736c6089aa6ce3802ec_nestedseg-graph.png](https://cdn.prod.website-files.com/5ff21113877dd79ed7913b57/6658a736c6089aa6ce3802ec_nestedseg-graph.png)

### P2TR(Pay-to-Taproot), Taproot

![https://cdn.prod.website-files.com/5ff21113877dd79ed7913b57/6658a7cd02d72f9a96f1a9a0_taproot-graph.png](https://cdn.prod.website-files.com/5ff21113877dd79ed7913b57/6658a7cd02d72f9a96f1a9a0_taproot-graph.png)

## Hashing vs Encryption

**Hashing** is a one-way function primarily used for verifying data integrity

**Encryption** is a two-way process used for securing data by making it unreadable without a key

# Reference

- https://youtu.be/bBC-nXj3Ng4?si=I6pTEQjEkxYVpXga
- https://personal.ntu.edu.sg/ehchua/programming/blockchain/bitcoin.html
- [https://learnmeabitcoin.com](https://learnmeabitcoin.com)