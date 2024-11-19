## Differences Between Bitcoin and Ethereum

### UTXO vs. Account-Based Models

#### Bitcoin: Transaction-Based (UTXO Model)

- **Unspent Transaction Outputs (UTXOs)**: Bitcoin uses a transaction-based model where transactions consume UTXOs as inputs and produce new UTXOs as outputs.

- **No Account Balances**: There are no account balances; instead, the sum of UTXOs associated with a public key represents the "balance."

- **Double-Spending Prevention**: Each UTXO can be spent only once, inherently preventing double-spending.

#### Ethereum: Account-Based Model

- **Accounts with Balances**: Ethereum maintains a global state of accounts, each with a balance that can be directly incremented or decremented.

- **Simplified Transactions**: Transactions specify the sender and receiver addresses and the amount, without referencing specific funds.

- **State Changes**: The state (balances, nonces, contract data) is updated with each transaction.

### Example: Transferring Funds

#### Bitcoin Example

If **User B** wants to transfer **3 BTC** to **User C**:

1. **B selects UTXOs** worth at least 3 BTC (e.g., one UTXO of 10 BTC).

2. **Creates a transaction**:

   - **Input**: References the 10 BTC UTXO.

   - **Outputs**:

     - **3 BTC** to **C**.

     - **7 BTC** back to **B** as change (new UTXO).

```mermaid
graph LR
  A --> Bbefore["B(10BTC)"]
  Bafter[B] --> C["C(3BTC)"]
```

---

```mermaid
graph LR
  A --> Bbefore["B(10BTC)"]
  Bafter[B] --> C["C(3BTC)"]
  Bafter[B] --> Bplum["B'(7BTC)"]
```

#### Ethereum Example

If **User B** wants to transfer **3 ETH** to **User C**:

1. **Transaction** specifies:

   - **From**: B's address.

   - **To**: C's address.

   - **Value**: 3 ETH.

2. **State Update**:

   - **B's balance** decreases by 3 ETH (plus gas fees).

   - **C's balance** increases by 3 ETH.

---

## Handling Double-Spending and Replay Attacks

- Double spending attack: A transfer money to B, A tries to spend it twice.

- Replay attack: A transfer money to B, B tries to let A transfer it twice.

<img width="1097" alt="shapes at 24-11-03 21 29 29" src="https://github.com/user-attachments/assets/8253664d-03a9-4bbf-9017-480be4c711b2">


---

## Ethereum Account Fields

Each Ethereum account contains the following fields:

- **Nonce**:

  - A counter representing the number of transactions sent from the account.

  - Used to prevent replay attacks and ensure proper ordering.

- **Balance**:

  - The amount of Wei owned by the account.

- **Storage Root**:

  - A 256-bit hash of the root node of a Merkle Patricia Trie that encodes the account's storage (for contract accounts).

  - For externally owned accounts (EOAs), this is the hash of an empty string.

- **Code Hash**:

  - The Keccak-256 hash of the EVM code of the account.

  - For EOAs, this is the hash of an empty string.

---

## Types of Accounts

- **Externally Owned Accounts (EOAs)**:

  - Controlled by private keys owned by users.

  - Can send transactions to other accounts.

- **Contract Accounts**:

  - Contain smart contract code.

  - Execute code when they receive a transaction or message call.

  - Controlled by their contract code.

---

## Account Creation Process

To create a new Ethereum account (EOA):

1. **Generate a Private Key**:

   - A randomly generated 256-bit number.

   - Example:

     ```
     0x4c0883a69102937d6231471b5dbb6204fe5129617082796465c0e4adfe1925d4
     ```

2. **Derive the Public Key**:

   - Use the Elliptic Curve Digital Signature Algorithm (ECDSA) over the secp256k1 curve.

   - The public key is a 512-bit number (uncompressed format).

3. **Compute the Address**:

   - **Keccak-256 Hash**: Hash the public key (excluding the initial byte indicating the format, if uncompressed).

     ```
     keccak256(public_key)
     ```

   - **Extract Address**: Take the last 20 bytes (40 hexadecimal characters) of the hash.

   - **Example Address**:

     ```
     0x5AEDA56215b167893e80B4fE645BA6d5Bab767DE
     ```

---

## Ethereum State Trees

### Storing Address-to-State Mapping

### Attempt 1: Using HashTable with Merkle Tree

Build a Merkle Tree with elements in the HashTable

How to update the state for each address? Each time when somebody updates the state, we need to rebuild the whole merkle tree.

### Attempt 2: Use Merkle Tree directly

**Inefficient Updates**: A basic Merkle tree would require rehashing an entire path from the updated leaf to the root.

---

## Tries and Patricia Trees

### Trie Data Structure

```plain
GENERAL
GENESIS
GOD
GO
GOOD
```

```mermaid
graph TD
    N0[Root]
    N1[G]
    N2[E]
    N3[N]
    N4[E]
    N5[R]
    N6[A]
    N7[L]
    N8[S]
    N9[I]
    N10[S]
    N11[O]
    N12[D]
    N13[O]
    N14[D]

    N0 --> N1
    N1 --> N2
    N1 --> N11
    N2 --> N3
    N3 --> N4
    N4 --> N5
    N4 --> N8
    N5 --> N6
    N6 --> N7
    N8 --> N9
    N9 --> N10
    N11 --> N12
    N11 --> N13
    N13 --> N14

    classDef endOfWord stroke-width:4px;
    class N7,N10,N11,N12,N14 endOfWord;

```

### Patricia Trie (Radix Trie)

- **Optimization**:

  - Compresses chains of single-child nodes.

  - Nodes can represent sequences of characters instead of single characters.

- **Benefits**:

  - Reduces the number of nodes and tree depth.

  - Improves lookup and update efficiency.

```mermaid
graph TD
    N0[Root]
    N1[G]
    N2[EN]
    N3[ERAL]
    N4[SIS]
    N5[O]
    N6[D]
    N7[OD]

    N0 --> N1
    N1 --> N2
    N2 --> N3
    N2 --> N4

    N1 --> N5
    N5 --> N6
    N5 --> N7


```

### Modified Merkle Patricia Trie

![worldstatetrie](https://github.com/user-attachments/assets/943f2506-e781-4771-b0cf-3bb03b47c1d0)


- **Combination**:

  - Merges the Patricia Trie with Merkle Tree hashing.

- **Node Types**:

  - NULL

  - **Branch Nodes**: Up to 16 children (for hexadecimal digits 0-F) and an optional value. `[0, 1, 2, … f, value]`

  - **Leaf Nodes**: Store a key (remaining path) and a value. `[ encodedPath, value ]`

  - **Extension Nodes**: Store a shared path and a pointer to the next node. `[ encodedPath, key ]`

- **Hashing**:

  - Each node is serialized (using RLP) and hashed.

  - The root hash represents the entire state tree.

---

## Recursive Length Prefix (RLP) Serialization

Used to encode nested arrays of binary data.

The RLP encoding function takes in an item. An item is defined as follows：

- a string (i.e. byte array) is an item

- a list of items is an item

- a positive integer is an item

- **Examples**:

  - **"dog"**:  `[0x83, 'd', 'o', 'g']`.

  - list \[ "cat", "dog" \]: `[ 0xc8, 0x83, 'c', 'a', 't', 0x83, 'd', 'o', 'g' ]`.

  

---

## Updating States in the Merkle Patricia Trie

Whenever a account changes, it does not happen in-place, instead, it will create new branches.


![eOwjD](https://github.com/user-attachments/assets/6035a4ee-14dc-4f5c-8484-a3db9382511b)



### Efficient State Updates

- **Immutable Data Structure**: Nodes are immutable; updating creates new nodes.

- **Path Copying**: Only the nodes along the path from the modified leaf to the root are changed.

- **Shared Subtrees**: Subtrees not affected by the update are shared between versions.

- **Benefits**:

  - **Rollback Capability**: Previous states are preserved, facilitating rollbacks.

  - **Fork Handling**: Easier to manage chain reorganizations due to multiple competing branches.

### Example: Account Balance Update

1. **Modify Leaf Node**: Update the leaf node containing the account's balance.

2. **Update Hashes**: Recompute hashes of parent nodes up to the root.

3. **New Root Hash**: The updated root hash represents the new global state.

## Ethereum's Tries

Ethereum maintains several tries for different aspects of the blockchain:

1. **State Trie**: Stores the mapping from account addresses to account states

2. **Storage Trie**: For contract accounts, stores the contract's storage data

3. **Transaction Trie**: Contains all the transactions included in a block

4. **Receipts Trie**: Stores the receipts of each transaction, including execution results


Radix Tree insert

1. Search the tree until we can make no further progress

2. two possible outcome

   1. Add a new outgoing edge labeled with all remaining elements in the input string

   2. if there is already an outgoing edge sharing a prefix with the remaining input string, we split it into two edges (the first labeled with the common prefix) and proceed

```plain
SLOW
SLOWING
insert SLOWER
```

```mermaid
graph TD
    N0[Root]
    N1[SLOW]
    N2[ING]

    N0 --> N1
    N1 --> N2
```

```mermaid
graph TD
    N0[Root]
    N1[SLOW]
    N2[ER]
    N3[ING]

    N0 --> N1
    N1 --> N2
    N1 --> N3
```

```plain
SLOW
insert SLOPE
```

```mermaid
graph TD
    N0[Root]
    N1[SLOW]

    N0 --> N1
```

```mermaid
graph TD
    N0[Root]
    N1[SLO]
    N2[W]
    N3[PE]

    N0 --> N1
    N1 --> N2
    N1 --> N3
```

```plain
SLOPE
SLOW
insert SLEEP
```

```mermaid
graph TD
    N0[Root]
    N1[SLO]
    N2[W]
    N3[PE]

    N0 --> N1
    N1 --> N2
    N1 --> N3
```

```mermaid
graph TD
    N0[Root]
    N1[SL]
    N4[O]
    N2[W]
    N3[PE]
    N5[EEP]
    N0 --> N1
    N1 --> N4
    N4 --> N3
    N4 --> N2
    N1 --> N5
```