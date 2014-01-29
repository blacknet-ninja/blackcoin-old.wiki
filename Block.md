The transactions history is permanently recorded in the network through items called blocks. A block is a record of some or all of the most recent transactions that have not yet been recorded in any prior blocks. Each block memorializes what took place immediately before it was created.

### Block structure

Field | sizeof | Description
------|-------------|---------
Magic number |4 | Always 0xE5E9E8E4
Block size | 4 | Number of bytes following up to end of block
Block header | 80 | Consists of [[6 items|Block header]]
Transactions count | 1 - 9 | Variable integer (VarInt)
Transactions set | Transactions size | List of [[transactions|transaction]]
Header signature |  <= 72 | Signature for [[proof-of-stake]] is placed here.