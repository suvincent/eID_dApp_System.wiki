# Welcome to the EID system wiki!

## This system contains four part 
1. [[eID system]]
2. [[Academic application]]
3. [[Voting application]]
4. [[fake news application]]

## installation
1. install Metamask and create a account first!
>[https://chrome.google.com/webstore/detail/metamask/nkbihfbeogaeaoehlefnkodbefgpgknn](https://)
2. install IPFS desktop
>[https://docs.ipfs.io/install/ipfs-desktop/#windows](https://)
3. clone the repo and run !
```
git clone https://github.com/suvincent/eID_dApp_System.git
npm init
npm install
npm run dev
```

## Project Files structure
In this project we seperate the front part into pages folder, and smart contract part into ethereum folder

```
project
│
└───Component
│
└───ethereum
│   │
│   └─eid
│   │
│   └─dresume
│   │
│   └─dvote
│   │
│   └─dnews
│   └─web3.js
│   
└───pages   
│   │
│   └─eid
│   │
│   └─dresume
│   │
│   └─dvote
│   │
│   └─dnews
│   └─index.js
│   └─_app.js
│
└───routes.js
│   
└───server.js
```