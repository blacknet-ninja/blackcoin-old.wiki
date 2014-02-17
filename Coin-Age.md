Coin age refers to the age of txn inputs. Coin age is equal to the number of coins sent times the average age on these coins. Age is measured in days. Age is reset to zero whenever a coin is sent AND whenever a coin provides a signature. Coin age could be used to calculate mandatory fees, block reward or proofhash target.

Novacoin uses consumed coin age for [[proof-of-stake]] block rewards calculation. 

```
Reward for 3650 CoinDays = 100 / (proof-of-stake difficulty / 0.03125) ^ (1/3)
nBlockReward = min(10, (coin age) * (Reward for 3650 CoinDays))
```