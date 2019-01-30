# What is Blockchain ?

Chain of Blocks of growing list of records (what type of records?). Each block records the transaction (What kind of transaction?). Each block is linked with a cryptographic has code to form the chain. 

Each block has two parts the header and the body.Block header which is basically a bunch of metadata about the block.

Various fields of **header metadata** is given below:

**Version**
    Describes the structure of the data inside the block. This is used so that computers can read the contents of each block correctly. 
**Last Block**
    An identification number for the previous block. We are trying to get one of these for the current candidate block. 
**Merkle Root**
    All of the transactions inside the block hashed together to form a single line of text. All of the fields are unique, but it would be fair to think of this as the most significant part of the block header. 
**Time(timestamp)**
    The current time. Always handy. 
**Target (Also called Nonce)**
    A value (Nonce) that miners work (called the puzzle, the high end computing is required just to find this Nonce) with to try and add candidate block to the blockchain. It is set by the bitcoin network, and will make more sense in a moment. 

In the Bitcoin world, a block contains more than 500 transactions on average. The average size of a block seems to be 1MB ([source](https://www.blockchain.com/charts/avg-block-size?)). In Bitcoin Cash ( a hard fork from the Bitcoin blockchain ), the size of a block can go up to 8MB. This enables more transactions to be processed per second.

![Blockchain structure](https://github.com/abdussamad007/certified-blockchain-solution-architect/blob/master/06-block_nonce_success.png)

**How to identify a Block in Blockchain?**
To identify a block, you have a cryptographic hash, a digital signature if you will. This is created by hashing the block header twice with the SHA256 algorithm. For example, this is a block. I will refer to this [block](https://www.blockchain.com/btc/block/000000000000000000301fcfeb141088a93b77dc0d52571a1185b425256ae2fb) as an example for this article.

The block header hash for this particular block is (right column): 000000000000000000301fcfeb141088a93b77dc0d52571a1185b425256ae2fb

We also can see the previous block's hash (right column): 0000000000000000004b1ef0105dc1275b3adfd067aed63a43324929bed64fd7

Remember that we used the second hash to create the first. Every block uses the previous block's hash to construct its own hash. The block hash is a unique identifier. You won't find two blocks with the same hash.

The other way to identify a specific block is the block height. The is the position of the block in the blockchain. Our example's block is in the 500312 position. This means that there are 500311 blocks before this one. Since the creation of the Bitcoin blockchain in 2009, 500312 blocks have been created ( at the time of writing obviously ).

A block height is not unique. Several blocks can compete for the same position in the case of a fork, like Bitcoin Cash for example. 


**Centralized System**

In an organization, computers are connected to each other which make a network. In the network, various tasks are completed by different computers and data is shared among computers. Every computer is controlled by different methods and different ways of processing are done on the network. On the network, some computers have high processing power as compared to others.

In centralized processing, one or more terminals are connected to a single processor. Note that terminal is the combination of mouse, keyboard, and screen. In-library there is one processor attached to different terminals and library users can search any book from the terminal (mouse, keyboard, and screen). In centralized processing all the terminals are controlled by a single processor (CPU) and any command can be fulfilled by a single processor and this type of network is called **centralized network.**

**Decentralized System**

In decentralized processing, there are different CPU connected on the network and each processor can do its job independent of each other. For example, in a Net cafe, all computers can perform their own tasks. This type of network is called **decentralized network.**

**Distributed System**

Another type of processing also exists named distributed processing. In this type of processing different CPU are connected to the network and are controlled by single CPU. For example in air reservation system there exists different terminals and processing is done from many locations and all the computers are controlled by the single main processor. This type of network is called **distributed network.**

I want to highlight some points where these three majorly differ.

**Points of Failure / Maintenance :**  Centralized systems are easy to maintain as there is only a single point of failure. Decentralized have more but still finite. Distributed systems are the most difficult to maintain.
    
**Fault Tolerance / Stability :** Centralized can be highly unstable. Kill the leader and there will be chaos. Kill the leader for a decentralized system and you will have many decentralized systems. Distributed systems are very stable and a single failure doesn’t do much harm.

**Scalability / Max Population :**  Centralized — low scalability, Decentralized — Moderate, Distributed — Infinite.

**Ease of development / Creation :**  Centralized systems can be created really fast, you pick up a framework and apply it everywhere. For Decentralized and Distributed, you have to first work out the lower level details like resource sharing (trade) and communications (transport).

**Evolution / Diversity :** Since centralized systems follow a single framework, they don’t have diversity and evolve slowly. But for Decentralized and Distributed systems, once the basic infrastructure is in place, evolution is tremendous.

Some Suggestions

* If you want to grow fast and scale is not a concern, go for centralized.
* If you are solving a problem of scale and not in hurry, choose distributed. If in hurry, choose decentralized.
* If you have a strong leader, choose centralized. But if you have good managers, then choose decentralized and if you have a lot of individual contributors, then choose distributed.