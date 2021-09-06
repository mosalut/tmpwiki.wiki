# Quick Start
<br />

## UNIX & other UNIX like systems:

#### Download
You should download the [mtcoin latest version](https://github.com/mosalut/mtcoin/releases/download/v0.9.1-beta/mtcoin-v0.9.1-beta.tar) here<br /><br />
#### Installation
To extract the downloaded tar file by<br />
`$ tar -zvxf mtcoin-v0.9.1-beta.tar`.<br />
The version in tar file name should be in accord with the actual situation.<br /><br />
After this, enter the extracted directory - _mtcoin_ and run<br />
`$ sudo ./install.sh`<br />
by root permission.<br /><br />
If there is any version of mtcoin that has been installed in the system until now, you should run<br />
`$ sudo ./uninstall.sh`<br />
by root permission before installation.<br />
**_Warning:  Uninstalling the program, the current node wallets will be deleted. Maybe you want to make a backup by copy file wallet.dat from $home/.mtcoin/ to anywhere._**<br /><br />

#### configuration
By installation, there will be a _.mtcoin_ folder created in you home directory, go into it:<br />
`cd ~/.mtcoin`<br />
Then you can see a file named _config_, Edit it:<br />
`$ vi config`<br />
go to section _[server]_, modify its content to seed node addresses and ports you know, and separate them by `,`. It looks like:<br />
`seed_address=xxx.xxx.xxx.xxx:xxxxx,yyy.yyy.yyy.yyy:yyyyy,zzz.zzz.zzz.zzz:zzzzz`<br /><br /><br />


## WINDOWS:
// todo


***

<br /><br /><br />

## Basic commands
#### Start RPC server
`$ mtcoind`<br />
Put it to the backround-end by type `ctrl + z` and excute `$ bg 1`<br /><br />

#### Initialization
`$ mtcoin-cli init`<br />
It's going to create the _db*_ folders in _.mtcoin_ and the genesis block as well.<br />
If there is any _db*_ in the directory before initialization, Maybe caused some errors.<br />
It can be resolved by reinstalling the program.<br />
you must wait a while, for the blockchain synchroning.<br /><br />

#### Looking over chain status
`$ mtcoin-cli getstatus`
<br /><br />

#### Getting a new wallet address
`$ mtcoin-cli getnewaddress`
<br /><br />

#### Listing all wallet addresses of this node
`$ mtcoin-cli listwallets`
<br /><br />

#### Looking over UTXOs
`$ mtcoin-cli listunspent`
<br /><br />

#### Mining
`$ mtcoind-cli startproof -address=_your wallet address_`<br />
It will not stop until mtcoind quit.

#### Stop mtcoind
`$ mtcoin-cli stop`