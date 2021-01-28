# Modularization
It costs a lot to update a smart contract on chain, and also new types of data will keep emerging for further applications.  
We set up a protocol to add in new types of data and new dApps.  
## 1. Define your data
In order to make your data accessible for dApps, you should define your data columns.  
The data structure is simply a mapping to mapping:  
> mapping(string=>mapping(string=>string))   

Take diploma as an example:  
![](https://imgur.com/bynz6D4)
1. Description  
i. Key  
ii. Value
