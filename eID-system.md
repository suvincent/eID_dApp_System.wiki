This system is an data-driven identity system. That is to say, you can't use any entities to perform some actions on some dApps, to do so, you have to make your dApp data-driven.  
Our dVoting is a perfect example. We do not restrict people to cast ballots, but our smart contract will check if he or she meets the requirements of certain campaign.  
# Entity
To satisfy the real society usage, we define two types of person, one for natural person and the other for legal person.  
Also, in order to have access for some legal people, we have to use some natural people as a portal to control some legal people.  
## Single-Controlled Entity, Natural Person
## Multiple-Controlled Entity, Legal Person
# Contract Whole View
![](https://imgur.com/6AMBGLf.jpg)
# Data Transmission
![](https://imgur.com/U94zvLh.jpg)
![](https://imgur.com/bYfrfum.jpg)
# Modularization
It costs a lot to update a smart contract on chain, and also new types of data will keep emerging for further applications.  
We set up a protocol to add in new types of data and new dApps.  
## Define your data
In order to make your data accessible for dApps, you should define your data columns.  
The data structure is simply a mapping to mapping:  
> mapping(string=>mapping(string=>string))   

The above strings correspond to description, key and value, respectively.  
Take diploma as an example:  
![](https://imgur.com/bynz6D4.jpg)
