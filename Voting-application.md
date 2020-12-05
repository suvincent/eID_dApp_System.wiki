# Vote
## Vote process
Every user (include voter and vote admin should have create eID account first)

### Vote admin's job:
1. Writing vote requirement into voter's registry
2. Log in
3. Create vote
4. Set up the vote questions
5. Set up the voter requirements
6. Set vote
7. Vote
8. Tally
### Voters' job: 
1. Log in
2. Enter vote address 
3. Go vote
4. Tally

## Update new smart contract
1. compile and deploy new contract address
```
cd ethereum/Vote 
node compile
node deploy
```
2. update the new address
>when node deploy command is set, then new contract address will be shown after deployed
>![](https://i.imgur.com/vwpUC5Q.png)
>copy and  the deployed address to the factory.js
>![](https://i.imgur.com/n0hAtLK.png)
refresh the pages then the contract will be updated
## Connect to eID

## hiding Vote Value