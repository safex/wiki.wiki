# Safexcore advanced functionality 

This document is draft, and current work in progress.


## Introduction

This proposal document describes advanced Safex functionality intended for milestone 2 release, as stated on the [roadmap](https://safex.io/roadmap).


## Transactions with advanced functionality

Basic Safex blockchain offers two types of outputs (UTXO - unspent transaction output) - token outputs and cash outputs. Equivalent types of inputs exists, and additionally block reward input for coinbase transaction input (miner reward) and token migration input. Transactions with version 1 are currently used exclusively on the network.

Transaction fields:

![Transaction Fields](https://github.com/safex/wiki/blob/master/AdvancedFunctionality/TransactionFields.png)

To attach advanced logic to the UTXO and enable advanced scenarios, new type of UTXO named  _txout_to_script_ will be used. Transaction version 2 will be used for transactions that can have _txout_to_script_ outputs. Additionally, version 2 transactions will have additional domain field in the extra signature, that should ease transaction verification with respect to the transaction domain. For example, domain could be “token_locking”, “title_markets”... . Version 1 transaction will continue to coexist on network for ordinary cash, token and migration transfers.

### Script transaction output

Fields:

**Keys** - array of public keys of the output owners. By having private key that matches public key, owner can use, “spend” script output. In some cases (e.g. token locking), there is one owner, but in more complex cases (e.g. escrow), there could be multiple owners (for example 2 out of 3 owners must sign output and transaction output must go through multiple steps to be fully utilized).

**Amount** - Safex cash amount that exist in the output. Like _txout_to_key_ output can hold Safex Cash, in the same way _txout_to_script_ output keeps Safex Cash.

**Token Amount** - Safex token amount that exist in the output. Like _txout_token_to_key_ output can hold Safex Tokens, in the same way _txout_to_script_ output keeps Safex Tokens.

**Script** - script is a command executed on the output in the process of transaction verification. _txout_to_script_ script field is parsed for command and its arguments, and is then executed, with the _txout_to_script_ output data field used to store result of the execution. Wallet/client is preparing transaction and creating/executing command and storing _txout_to_script_ state/result of command execution in the data field, and blockchain node in the process of transaction verification executes command again and check if resulting state of the output matches and is valid.
 

**Data** - output data field, keeps result of the command execution and final state and data of output

![Txout_to_script fields](https://github.com/safex/wiki/blob/master/AdvancedFunctionality/TxoutToScript.png)






