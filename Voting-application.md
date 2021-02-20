# Vote 
This wiki will contain the conept, what every role should do, and how to develop the web and solidity code. 


## Vote Concept
the concept of this voting application can be illustrated by figure 1, and every user (include voter and vote admin should have create eID account first) can access the data on the blockchain, however the power to change the written data is rule by the smart-contract, And in the Eid system defines that one account can write the attribute to the receiver, only when the receiver agree then the data will be written successfully.

Before the vote begins, Vote admin account should write the attribute to the voters' registry (usually the admin will be the country),and this attribute will be viewed as the ticket to access this vote.

When the attribute has already been written, we can start to set the Vote detail, such as the vote time, candidates, voter requirement... etc.

After we set the Vote and confirmed the setting , we cannot change the setting any more to protect fairness,  and then the Voter can start voting!

When voters send their vote, the system will first check their identity by going to their account and check the attribute if there is a correct attribute set by the vote admin, the smart contract will write the voter value into the blockchain.

> ![](https://i.imgur.com/FY1x2wS.png)
>
> figure 1
> ![](https://i.imgur.com/XZn6AQn.png)
> figure 2



### Connect to eID
In this application there are two part that make the connection to eID, they are write into registry and Validate (figure1) respectively.the content written into registry is the attribute set by vote admin, and Validate part is to check this written value so that the system can limit the people to vote. Connecting to the Eid has advantages, for application we do not need to memory user info, we can lower the cost the store voter data; for user their info will be kept by their account, they can reuse the account info so that they don't need to key their information  every time they want to user the EID services. 

### hiding Vote Value
> ![](https://i.imgur.com/jFZGC2k.png)
> figure 3
> ![](https://i.imgur.com/ZztajfO.png)
> figure 4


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

## Vote development
### Vote file structure - smart contract
the smart contracts are place in the ethereum/Vote/contract folder, when we want to update our new contract, run the **compile.js** script, then the script will compile the .sol file in the contract folder and generate the compiled result to ethereum/Vote/build folder.

and then run the **deploy.js** ,the deploy script will take the files in the build folder, extract the abi and bytecode, and through infura's api to deploy your factory contract

As for the rest of the files, like factory.js, mailbox.js, registry.js, vote.js, they all take the target contract abi. When giving these js file the deployed contract address, then we can control the smart contract by the abi and address and call the function in the contract

and the next part is the command to update the contract.

```
project
│
└───Component
│
└───ethereum
│   │
│   └─Vote
│   │  │
│   │  └─ build
│   │  │
│   │  └─ contract
│   │  │
│   │  └─ compile.js
│   │  │
│   │  └─ deploy.js
│   │  │
│   │  └─ factory.js
│   │  │
│   │  └─ mailbox.js
│   │  │
│   │  └─ registry.js
│   │  │
│   │  └─ vote.js
│   │ 
│   └─web3.js
```

### Update new smart contract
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
### Vote file structure - webpages
in this part will introduce the structure of the vote website.
```
project
│
└───Component
│   
└───pages   
│   │
│   └─dvote
│   │  │
│   │  └─ home.js
│   │  │
│   │  └─ admin.js
│   │  │
│   │  └─ index.js
│   │  │
│   │  └─ status.js
│   │  │
│   │  └─ vote.js
│   │  
│   └─index.js
│   │  
│   └─_app.js
│
└───routes.js
│   
└───server.js
```

* index.js

the login page for the vote website, user need to insert their address and then router will use the address to route to your home page.

* home.js

the home page will act as the dash board of the vote website, it will show all the vote created by user,the link to their setting(admin.js),vote page(vote.js),status(status.js), and can create the new vote contract. 

* admin.js

setting page for the vote, and set the time, voter num, candidates, limitation for the voters...etc.

* vote.js

at the vote time we can go to this page , send you vote.

* status.js

status page will show the voters who has voted (show the address) and the vote result
* routes.js

the routing rule will be set here, it will let us know which kind of url will be routed to which pages
![](https://i.imgur.com/6Sxw947.png)

