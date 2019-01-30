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
![Blockchain structure](https://github.com/abdussamad007/certified-blockchain-solution-architect/blob/master/06-block_nonce_success.png)

