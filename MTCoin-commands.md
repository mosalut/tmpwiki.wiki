# MTCoin commands

### init ###
It's going to create the db* folders in .mtcoin and the genesis block as well.<br />
If there is any db* in the directory before initialization, Maybe comes some errors.<br />
It can be resolved by reinstalling the program.<br />
you must wait a while, for the block chain synchronizing.<br /><br />

By command init, you could create the brand new databases of a chain.<br />
It include a status database,a block database,a index database and a UTXO set database. A genesis block's content and its information will be in these database as well.<br />
Command init only should just be executed once in the whole life cycle of a chain.<br />
`$ mtcoin-cli init`

### getstatus ###
It's going to show the global status of a block chain.<br /><br />

By command getstatus, you could see the columns below:<br />
```
best height: 200 // The height of the moment latest block of a chain.
circulating supply: 5522147.26562500 // total balance of MTC in a chain.
best hash: 000000001260760e1b97624ac1c662f76dc46c687a1056a8c4fb2e54a9439015 // The hash of the moment latest block of a chain.
best target bits: 0x1d043c38 // The target bits of the moment latest block of a chain.
target bits: 0x1d10f0e0 // The target bits of the being current mined block.
best difficulty: 60.44444444 // The difficulty of the moment latest block of a chain.
difficulty: 15.11111111 // The diffculty of the current being mined block.
hash rate: 422543 // The hash rate required by the current mining.
mining duration: 2416 // The actrual mining time of the latest block of a chain.
coins: // The type of coins and its basic content.
        coin id: 0000
        coin name: mtc
```

### getblockchain ###
### getblock ###
### getindex ###
### getblockbyheight ###
### getrawtradition ###
### gettransaction ###
### gettransactionbytradition ###
### gettradition ###
### createrawtradition ###
### decoderawtradition ###
### sign0 ###
### sign1 ###
### sendrawtradition ###
### getbesthash ###
### getnewaddress ###
### startproof ###
### stop ###
### getwallets ###
### listwallets ###
### listpublics ###
### setremotewallets ###
### getunspent ###
### listunspent ###
### getpeerinfo ###
### getcoindetail ###
### sync ###