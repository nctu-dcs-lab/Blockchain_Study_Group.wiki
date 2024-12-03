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

# GHOST

## orphan block, stale block, and uncle block

```mermaid
graph LR
  N0[0]
  N1[1]
  N2[2]
  N3[3]
  N4[4]
  N5[5]
  N6[6]
  N7[7]

  N0 --- N1
  N1 --- N2
  N1 --- N3
  N1 --- N4
  N3 --- N5
  N1 --- N6

classDef mainChain fill:#f9f;
classDef uncle fill:#0bf;
class N0,N1,N3,N5 mainChain;
class N2,N4 uncle;
```

In the diagram above:

- **Main Chain Blocks:** Nodes 0, 1, 3, and 5 form the main chain (highlighted in pink).

- **Uncle Blocks:** Nodes 2 and 4 are uncle blocks (highlighted in blue).

- **Stale Block:** Node 6 is a stale block.

- **Orphan Block:** Node 7 is an orphan block (not connected in the diagram).

## BitCoin fork vs Etheurm fork

- Bitcoin: \~10 minutes per block

  - With longer block times, forks are less frequent. Orphan (stale) blocks occur but have a minimal impact on miners and network security.

- Etheurum: \~15 seconds per block. → 

  - Shorter block times lead to a higher chance of forks, resulting in more wasted work for miners

  - Individual miners may be disadvantaged compared to larger pools

### Potential Problem: Mining Centralization

If Ethereum used Bitcoin's longest-chain consensus mechanism without modifications, it could encourage miners to prioritize extending blocks from large mining pools to increase their chances of being on the main chain. This would lead to centralization.

```mermaid
graph LR
  N0[0]
  N1[1]
  N2[Individual Miner]
  N3[Mining Pool]
  N4[Individual Miner]

  N0 --- N1
  N1 --- N2
  N1 --- N3
  N1 --- N4
```

Individual miners might prefer to build on blocks from mining pools, which undermines decentralization.

## GHOST (Greedy Heaviest Observed Subtree) Protocol

![ghost](https://github.com/user-attachments/assets/441a93ee-01e1-46a1-b9ef-d23ea4f4d862)


Instead of simply choosing the longest chain, GHOST selects the chain with the heaviest subtree, considering not just the length but also the number of blocks (including uncles) in each subtree.

- Given the longest chain rule, the main chain will be `0 <- 1B <- 2D <- 3F <- 3F <- 4C <- 5B`

- Given the GHOST protocol, the main chain will be `0 <- 1B <- 2C <- 3D <- 4B`



### Block Reward

Every normal block gets 3ETH

- Normal Blocks

  - Each mined block rewards the miner with 2 ETH

  - Each block can include up to 2 uncle blocks

- Reward for Miner of Uncle Block

  $$
  \text{Uncle Reward} = \left( \frac{\text{Uncle Block Number} + 8 - \text{Including Block Number}}{8} \right) \times \text{Block Reward}
  $$

  If normal block include a uncle block, the owner of the normal block gets 1/32 of 2ETH, and the owner of the uncle block gets 7/8 of 2ETH

Each normal block can include up to 2 uncle block

```mermaid
flowchart LR
  N0[0]
  N1[1]
  N2[2]
  N3[3]
  N4[4]
  N5[5]
  N6[6]
  N7[7]
  N8[8]
  N9[9]

  U2
  U3
  U4
  U5
  U6
  U7

  N0 --- N1
  N1 --- N2
  N2 --- N3
  N3 --- N4
  N4 --- N5
  N5 --- N6
  N6 --- N7
  N7 --- N8
  N8 --- N9

  N2 --- U2
  N3 --- U3
  N4 --- U4
  N5 --- U5
  N6 --- U6
  N7 --- U7
```

Each uncle block gets 7/8, 6/8, 5/8, 4/8, 3/8, 2/8 of 2 ETH

### When including an uncle block in the normal block should we execute the transaction in the uncle block?

No, transactions included in uncle blocks are **not executed**. When an uncle is referenced in the main chain, only its header information is included. This prevents conflicts, as transactions in uncle blocks might clash with those in the main chain.

### Why Not Include the Children of Uncle Blocks?

Forking attack will be more affordable.



## LMD-GHOST and **Gasper**

extends the original GHOST protocol by incorporating validators' latest attestations (votes) to weigh branches of the chain

```mermaid
graph TD
    C0[Checkpoint]
    C1[Block 1]
    C2[Block 2]
    C3[Block 3]
    C4[Block 4]

    C0 --> C1
    C1 --> C2
    C1 --> C3
    C3 --> C4

    subgraph Attestations
        V1[Validator 1]
        V2[Validator 2]
        V3[Validator 3]
        V4[Validator 4]
        V5[Validator 5]

        V1 --> C2
        V2 --> C2
        V3 --> C4
        V4 --> C4
        V5 --> C4
    end
```

**Validators and Attestations:**

- In PoS Ethereum, validators are responsible for proposing and attesting(vote) to blocks.

- Each validator periodically broadcasts an attestation (a vote) indicating the block they consider to be the head of the chain.


![aea369ae5f50f9eed3a0cbae2dad33f096043fe0 png](https://github.com/user-attachments/assets/e566190e-a4a9-4b04-87b0-cbf355d8c9e4)


### Finality

Finality is a property of certain blocks that means they cannot be reverted unless there has been a critical consensus failure and an attacker has destroyed at least 1/3 of the total staked ether. Finalized blocks can be thought of as information the blockchain is certain about. 

![08134d0777aa61ad243c4ec62f4128c126ee8f01 png](https://github.com/user-attachments/assets/c7b1a30a-8f52-4988-8791-bd01a4c1d426)


A block must pass through a two-step upgrade procedure for a block to be finalized:

- Two-thirds of the total staked ether must have voted in favor of that block's inclusion in the canonical chain. This condition upgrades the block to "justified". Justified blocks are unlikely to be reverted, but they can be under certain conditions.

- When another block is justified on top of a justified block, it is upgraded to "finalized". Finalizing a block is a commitment to include the block in the canonical chain. It cannot be reverted unless an attacker destroys millions of ether (billions of $USD).


### LMD-GHOST

LMD-GHOST stands for "latest message-driven greedy heaviest observed sub-tree".

Select the fork with the greatest accumulated weight of attestations as the canonical one (greedy heaviest subtree) and that if multiple messages are received from a validator, only the latest one is considered (latest-message driven).

### Validators

To participate as a validator:

- Deposit 32 ETH into the deposit contract.

- Run three separate pieces of software: an execution client, a consensus client, and a validator client.

Validators receive new blocks from peers on the Ethereum network

- The validator re-executes the transactions in the block to verify that the proposed changes to Ethereum’s state are valid and check the block signature

- The validator sends a vote (called an attestation) in favor of the block across the network.

If validators vote for an invalid block, they risk incurring slashing penalties.
