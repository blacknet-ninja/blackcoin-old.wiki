The transactions history is permanently recorded in the network through items called blocks. A block is a record of some or all of the most recent transactions that have not yet been recorded in any prior blocks. Each block memorializes what took place immediately before it was created.

### Block structure

Field | Description | sizeof
------|-------------|---------
Magic number | Always 0xE5E9E8E4 |4
Block size | Number of bytes following up to end of block | 4
Block header | Consists of [[6 items|Block header]] | 80
Transactions count | Variable integer (VarInt) | 1 - 9
Transactions set | List of [[transactions|transaction]] | Transactions size
Header signature | Signature for [[proof-of-stake]] is placed here. |  <= 72