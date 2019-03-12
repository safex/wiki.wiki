
This document is draft, and current work in progress. Comments and contributions are welcome.


## Introduction

This proposal document describes advanced Safex functionality intended for milestone 2 release, as stated on the [roadmap](https://safex.io/roadmap).


## Transactions with advanced functionality

Basic Safex blockchain offers two types of outputs (UTXO - unspent transaction output) - token outputs and cash outputs. Equivalent types of inputs exists, and additionally block reward input for coinbase transaction input (miner reward) and token migration input. Transactions with version 1 are currently used exclusively on the network.

Transaction fields:

![Transaction Fields](https://github.com/safex/wiki/blob/master/AdvancedFunctionality/TransactionFields.png)

To attach advanced logic to the UTXO and enable advanced scenarios, new type of UTXO named  `txout_to_script` will be used. Transaction version 2 will be used for transactions that can have `txout_to_script` outputs. Additionally, version 2 transactions will have additional domain field in the extra signature, that should ease transaction verification with respect to the transaction domain. For example, domain could be “token_locking”, “title_markets”... . Version 1 transaction will continue to coexist on network for ordinary cash, token and migration transfers.

### Script transaction output

Fields:

**Keys** - array of public keys of the output owners. By having private key that matches public key, owner can use, “spend” script output. In some cases (e.g. token locking), there is one owner, but in more complex cases (e.g. escrow), there could be multiple owners (for example 2 out of 3 owners must sign output and transaction output must go through multiple steps to be fully utilized).

**Amount** - Safex cash amount that exist in the output. Like `txout_to_key` output can hold Safex Cash, in the same way `txout_to_script` output keeps Safex Cash.

**Token Amount** - Safex token amount that exist in the output. Like `txout_token_to_key` output can hold Safex Tokens, in the same way `txout_to_script` output keeps Safex Tokens.

**Script** - script is a command executed on the output in the process of transaction verification. `txout_to_script` script field is parsed for command and its arguments, and is then executed, with the `txout_to_script` output data field used to store result of the execution. Wallet/client is preparing transaction and creating/executing command and storing `txout_to_script` state/result of command execution in the data field, and blockchain node in the process of transaction verification executes command again and check if resulting state of the output matches and is valid.
 

**Data** - output data field, keeps result of the command execution and final state and data of output

![Txout_to_script fields](https://github.com/safex/wiki/blob/master/AdvancedFunctionality/TxoutToScript.png)

C++ definition of _txout_to_script_:
```
    struct txout_to_script
    {
        std::vector<crypto::public_key> keys;
        uint64_t amount = 0; //Safex Cash amount
        uint64_t token_amount = 0; //Safex Token amount
        std::vector<uint8_t> script; //Contains Safex protocol layer commands
        std::vector<uint8_t> data; //Local output data and state
    };
```
### Script transaction input

Fields:


**Prev** - hash of the _txout_to_script_ which state is referenced in this input, which is “used” for this input.

**Key Image** - proof that the owner of _txout_to_script_ has private keys and is able to “spend” it. Also prevents double spend

**Amount** - cash amount input to the transaction, must be equal to spent `txout_to_script` amount

**Token Amount** - token amount input to the transaction, must be equal to spent `txout_to_script` token amount

**Script** - script is a command executed on the input of transaction in the process of transaction verification. `txin_to_script` script field is parsed for command and its arguments, and is then executed. Input data/state of the referenced (spent) `txout_to_script` gives context for the command execution. Result of the execution is used further in creation of the transaction outputs.

C++ definition:
```
struct txin_to_script
{
 crypto::hash prev; //Hash of the previous txout_to_script that is being "spend" and its state used as input
 crypto::key_image k_image = AUTO_VAL_INIT(k_image); // double spending protection, only owner of previous txout_to_script can use it
 uint64_t amount = 0; //Safex Cash amount as input
 uint64_t token_amount = 0; //Safex Token amount as input
 std::vector<uint8_t> script; //Contains Safex protocol layer commands executed on txout_to_script state

};
```

## Safex command protocol

Safex Command protocol is intended to expand functionality of the blockchain and to enable easy addition of the new features without having to make significant changes to the current blockchain core protocol. It may be arguably considered as new protocol layer on top of current Safex blockchain basic protocol.

Commands in `txout_to_script` script field have the following format:

![Command](https://github.com/safex/wiki/blob/master/AdvancedFunctionality/Command.png)

Wallet/client will create command and put it result execution in the `txout_to_script` data field. Node will execute command again and check if the transaction/output state is correct and valid.

Data byte field in the output will keep result of the command execution and final state of the output. Command parameters and result format and meaning is command specific and will be fixed for every command.


| Domain | Command | Command code | Arguments | Result
| ------------- | ------------- | ------------- | ------------- | -------------
|  | nop | 0x00 | None | Ignore script field, nothing to execute
| token_locking | Token Lock | 0x01 | Local token amount | Global id of locked tokens output, block height, number of tokens locked
| token_locking | Token Unlock | 0x02 | Local token amount | Keyimage of spent token locked txout_to_script
| token_locking | Collect Interest | 0x03 | Id of the locked tokens input | Keyimage of spent token locked txout_to_script


### Token locking/unlocking

In order to earn interest from tokens in possession, token holders will be able to lock tokens. Tokens must be locked for at least minimum defined period of time to collect fee (for example 1000 blocks) and will stay locked until they are manually unlocked by request with another transaction. There will be minimum amount of tokens to be locked (for example 10000 tokens). Token interest will be calculated  for every rounded 1000 blocks, by summing all collected fees from trading and dividing it to the number of locked tokens. If one token holder tokens stay locked for example for 20400 blocks, interest would be calculated as sum of twenty 1000-blocks-window interests for that period.

Fee collection will happen in the token unlock procedure, where calculated interest will be output of the transaction together with the unlocked tokens that return to their holder as `txout_token_to_key` UTXO. No tokens will be burned during lock/unlock process. On demand token locking/unlocking will cost only small Safex Cash transaction fee that miners take to include transaction in the block. Alternative solution to regularly distribute fee to all token holders with locked tokens is abandoned because of the high cost and possible big number of token holders.
It will be possible for token holder to collect interest, and relock tokens (restart window for locked tokens) in one single atomic transaction, named _collect_.

Locked token outputs (in the form of `txout_to_script`) will be tracked in the separate database table. Nodes will also keep track of all collected network fee outputs.

![Token lock](https://github.com/safex/wiki/blob/master/AdvancedFunctionality/TokenLock.png)

![Token Unlock](https://github.com/safex/wiki/blob/master/AdvancedFunctionality/TokenUnlockComand.png)

### Fee collection 

Accounts and trade offers will be covered later in this document. This illustration is for the purpose of fee collection demonstration. As output of every fulfilled trade offer, there will be Safex cash output that will belong to the network and will be input in fee calculation and redistribution.

![Trade offer purchase](https://github.com/safex/wiki/blob/master/AdvancedFunctionality/TradeOfferPurchase.png)


