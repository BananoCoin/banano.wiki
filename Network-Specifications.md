## Units

Internally, the node uses 'RAW' as the smallest unit. 

1 Banano is 10^29 RAW (100000000000000000000000000000). In other words, a Banano has up to 29 digits after the decimal separator. 

1 Banoshi is 10^27 RAW (1000000000000000000000000000)

1 Banano is 100 Banoshi

Blocks with 1 RAW transaction size will be completely valid and will be processed by all nodes, but by default, wallets will not process _incoming_ transactions smaller than 1 Banoshi, and some wallets are not intended to _send_ small fractions of Banano. The many digits could be used for data encoding for example. 

The maximum supply is 2^128 RAW (340282366920938463463374607431768211455 RAW = 3 402 823 669 Banano) of which some are being burnt. The burn account is ban_1burnbabyburndiscoinferno111111111111111111111111111aj49sw3w


## Default ports

Node-to-node communication: 7071 (TCP and UDP)

RPC: 7072 (TCP. Disabled by default)

IPC: 7073 (Disabled by default)

Websocket: 7074 (Introduced in V20. Disabled by default)

Default NANO ports for comparison: TCP 7075, RPC 7076, IPC 7077, WS 7078


## Hardware requirements for nodes

SSD storage is highly recommended. 1GB of RAM will work, but 2GB+ are recommended. 2 or more cpu cores are recommended. Currently, the nodes will download the whole ledger history, which consumes roughly 10GB of disk space.


## Querying the node

In order to communicate with the Node, you can use CURL with json-strings on the RPC port, or you can use a custom IPC wrapper, or [CLI parameters](https://github.com/nanocurrency/raiblocks/wiki/Command-line-interface) for a small set of operations. The capabilities do not completely overlap. For a list of all important RPC commands, go to [the NANO RPC guide](https://github.com/nanocurrency/raiblocks/wiki/RPC-protocol). Commands involving NANO units will not work on the Banano network however.


## Addresses

Banano addresses start with either ban_1 or ban_3, and they are 64 characters long. The last 8 characters are a checksum. So it's virtually impossible to send Banano to nonexistent addresses unvoluntarily.

Banano addresses are all-lowercase, and the Base32 table does not contain the characters 0,2,L,V

You do not necessarily need a node to generate addresses, if you have a cryptographic library in your desired language. There also is a [client-side paperwallet generator](https://banano.cc/paperwallet/) and a [vanity generator](https://github.com/BananoCoin/banano-vanity).

Regex for checking the characters of an address: `/^ban_[13][13456789abcdefghijkmnopqrstuwxyz]{59}$/` (does not check the checksum)


## Seeds and private keys

A seed is used to generate multiple private keys without having to write them all down separately. The regular seeds and private keys are 64 characters long, consisting of hexadecimal characters. Regex for checking a valid seed or private key: `/^[A-F0-9]{64}$/` 
There also are mnemonic seeds (word seeds), which are not commonly uses among Banano apps. 

The BIP44/SLIP44 coin type index is "198". Only the Ledger Nano S uses this key derivation scheme at the moment. Other wallets directly translate the Hex seed to a mnemonic seed, using the standard word list.

BANANO does not offer master public keys at the moment. You need to either keep the seed available, or generate a lot of addresses in advance. There also is technique called "camo banano", which is a case study at the moment, that allows the sender to generate covert child keys on behalf of the recipient.

N of M multisig sending restrictions are not prossible at the moment. N of N multisig is possible, but not implemented in most wallets. 


## Blocks

By default, a node will download the complete block lettuce, so you can query the node for other peoples' accounts. To see the current local block count, use `curl -g -d '{ "action": "block_count" }' '[::1]:7072'` which will output e.g.
`{ "count": "3882630", "unchecked": "0" }`. A complete synchronisation should only take a couple of minutes. 


Block generation, hashing and signing works the same as NANO. The purpose of a block (send/receive/...) is mainly determined by the difference of the balance when compared to its predecessor. For a detailed graphic guide on how a block is built, go to [the Nanoo.tools website](https://nanoo.tools/state-blocks-guide)

Keep in mind that blocks do not contain timestamp consensus. As of node V18 however, the node will internally record the block discovery timestamp.


## Proof of Work

For each transaction, you will need to calculate a nonce that exceeds the target threshold of after concatenating it with the previous block's hash (or the account's public key if it's the first block) and hashing it afterwards. The minimum threshold for Banano is ff ff fe 00 00 00 00 00 (Nano: ff ff ff c0 00 00 00 00 which is 8 times more work on average). You can outsource work generation to a cluster of servers or the users if you want. For standard applications, outsourcing is not necessary. 


## Files and directories

The Bananode node unix binary is called ./bananode

As of V.18, the default directory for node configuration, logs, blockchain and wallet data is `~/BananoData` . You can override this with a special parameter `nohup ./bananode --daemon --data_path /root/mybananodatadir &`

banano's data directory mainly contains 
* log folder (logging detail can be adjusted in config.json)
* backup folder (contains a copy of the private keys, auto-refreshed every 5 minutes, can be disabled completely. It's unencrypted if you didn't set a wallet password)
* data.ldb (contains all the block data, about 8GB after full sync)
* wallet.ldb (contains your private keys. It's unencrypted if you didn't set a wallet password)
It may also include: config.json wallets.ldb-lock data.ldb-lock snapshot.ldb config_rpc.toml config-nano-pow-server.toml config-qtwallet.toml

Starting with V20, you can delete the json config files which will make the node use default values. To override default values, you can then create these files:
* config_node.toml
* config_rpc.toml


## Magic Packets

To avoid clashing with NANO nodes, the network sets a Banano header for each network communication packet. Banano uses `BX` for the mainnet (NANO: RC). Betanet currently is not in use (Nano: NB). For private testnet, the magic packet is `BZ` (NANO: RA).