# Ethereum Transaction and Receipt Trees

Transaction and Receipt Trees uses the same data structure as state tree — Merkle Patricia Trie

## Transaction Tree

The Transaction Tree is a Merkle Patricia Trie that contains all the transactions included in a particular block. Each block in Ethereum has its own Transaction Tree, which is independent of the Transaction Trees of other blocks.

Each transaction in Ethereum includes the following parameters:

- from: the address of the sender, that will be signing the transaction

- to: the receiving address

- signature: the identifier of the sender. This is generated when the sender's private key signs the transaction and confirms the sender has authorized this transaction

- nonce: a sequentially incrementing counter which indicates the transaction number from the account

- value:  amount of ETH to transfer from sender to recipient

…

## Receipt Tree

The Receipt Tree is a Merkle Patricia Trie that stores the receipts of each transaction included in a block. A receipt contains the outcome of the transaction execution, along with logs and other metadata.

### Why?

- The execution of smart contract is complex

- More easy to search the result



Each transaction receipt includes the following parameters:

- Status: Indicates whether the transaction was successfully executed (`1`) or reverted (`0`).

- Cumulative Gas Used: The total amount of gas used in the block up to and including the transaction.

- Logs Bloom: A 256-byte Bloom filter constructed from the logs in the receipt, used for efficient searching.

- Logs: An array of log entries generated during transaction execution, which can be used for event filtering and handling.

## **Difference Between State Tree and Transaction/Receipt Trees**

While all three trees use the Merkle Patricia Trie structure, they serve different purposes:

- **State Tree**: Represents the entire global state of the Ethereum blockchain at a given point in time, including account balances, contract code, and storage. Nodes in the State Tree can be shared between different states across blocks, optimizing storage through deduplication.

- **Transaction and Receipt Trees**: Specific to each block, these trees represent the transactions included in that block and their execution results, respectively. They are independent from one block to another.

## Use case

1. Merkle Proof

2. More complex search (e.g. you want to find all the transaction related to some smart contract in the past 10 days.)

### Bloom Filters in Ethereum

A **Bloom filter** is a space-efficient probabilistic data structure used to test whether an element is a member of a set. Bloom filters can yield false positives but never false negatives. In Ethereum, Bloom filters are used in transaction receipts and block headers to enable efficient searching for logs and events.

![Bloom_filter svg](https://github.com/user-attachments/assets/6c0b8cd0-9107-455a-8801-093c45c4af7c)



### Usage in Ethereum

- **Transaction Receipts**: Each receipt includes a `logsBloom` field—a Bloom filter constructed from the logs generated during the transaction execution.

- **Block Headers**: Each block header contains a `logsBloom` field that aggregates the Bloom filters of all transaction receipts in the block.

### **Pros:**

- **Space Efficiency**: Provides a compact representation of logs, reducing storage requirements.

- **Fast Membership Testing**: Allows quick checks to determine if a log or event might be present in a block or transaction.

**Cons:**

- **False Positives**: May indicate that an element is possibly in the set when it is not, necessitating further verification.

- **No Element Retrieval**: Cannot retrieve the actual elements directly from the Bloom filter; it only indicates potential presence.

### Use Case Example: Searching for Smart Contract Events

In each Receipt will have a Bloom filter, and each block will also have a bloom filter which contains all the bloom filter in the block.

Example: you want to find all transactions related to a specific smart contract over the past 10 days:

1. **Search Block Bloom Filters**: For each block within the timeframe, examine the `logsBloom` in the block header for a potential match with the smart contract's address or event signature.

   - **If the Bloom filter does not indicate a match**, you can skip the block without further checks.

   - **If the Bloom filter indicates a possible match**, proceed to the next step due to potential false positives.

2. **Examine Transaction Receipts**: For blocks with a potential match, inspect the `logsBloom` in each transaction receipt within the block.

3. **Retrieve and Verify Logs**: For receipts indicating a possible match, retrieve the logs to verify if they correspond to the smart contract events of interest.

