# MTCoin commands

### init ###
`$ mtcoin-cli init`<br />
It's going to create the db* folders in .mtcoin and the genesis block as well.<br />
If there is any db* in the directory before initialization, Maybe comes some errors.<br />
It can be resolved by reinstalling the program.<br />
you must wait a while, for the block chain synchronizing.<br /><br />

By command init, you could create the brand new databases of a chain.<br />
It include a status database,a block database,a index database and a UTXO set database. A genesis block's content and its information will be in these database as well.<br />
Command init only should just be executed once in the whole life cycle of a chain.<br /><br />

### getstatus ###
`$ mtcoin-cli getstatus`<br />
It's going to show the global status of a block chain.<br /><br />

By command getstatus, you could see the columns below:<br />

##### best height #####
> The height of the moment latest block of a chain.<br />
##### circulating supply #####
> Total balance of MTC in a chain.<br />
##### best hash #####
> The hash of the moment latest block of a chain.<br />
##### best target bits #####
> The target bits of the moment latest block of a chain.<br />
##### target bits #####
> The target bits of the being current mined block.<br />
##### best difficulty #####
> The difficulty of the moment latest block of a chain.<br />
##### difficulty #####
> The diffculty of the current being mined block.<br />
##### hash rate #####
> The hash rate required by the current mining.<br />
##### mining duration #####
> The actual mining time of the latest block of a chain.<br />
##### coins #####
> The type of coins and its basic content.<br />
<br />

### getblockchain ###
`$ mtcoin-cli getblockchain [-top=value]`
It's going to list blocks of a chain order by descending. The top option is not required, it assigns the quantity of blocks that should be listed and the default is 10.<br />

By command init, you could see the columns below:<br />
#### head ####
> the block's head.<br />
#### traditions ####
> the traditions in the block.<br />
<br />

In the _head_:
##### version: #####
> The version of this program.<br />
##### hash: #####
> The hash of the block.<br />
##### prev hash: #####
> The previous block's hash.<br />
##### merkle hash: #####
> The merkle root of The traditions in the block.<br />
##### end timestamp: #####
> The timestamp at the block being mined out.<br />
##### mining duration: #####
> The actual time of mining.<br />
##### target bits: #####
> The target bits of this mining.<br />
##### target bits hex: #####
> Display target bits in hex.<br />
##### nonce: #####
> A nonce number of the block.<br />
<br />

### getblock ###
`$ mtcoin-cli getblock _-hash=a-block-hash_`<br />
It's going to display a block by its hash.The option _hash_ is required, it assigns a hash to match out the block.<br />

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