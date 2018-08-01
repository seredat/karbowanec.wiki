Welcome to the Karbo Wiki!

Use the menu to the right to navigate to documentation.

## Minimum mixin

Please bear in mind that in the v. 1.5.3 **minimum mixin limit is set to 2**, it is still possible to send with zero mixin although this is undesirable and is not recommended. 

If you experience problems with sending transactions with errors like _'Mixin count is too big',_ please use _**fusion transactions**_ to optimize your wallet inputs (described in wiki documentation:  [estimateFusion()](https://github.com/seredat/karbowanec/wiki/RPC-Wallet-API#Estimate_fusion) and [sendFusionTransaction()](https://github.com/seredat/karbowanec/wiki/RPC-Wallet-API#Send_fusion_transaction)). Fusion transactions are free!

## Adaptive fee

Also in v. 1.5.3 **adaptive minimal transaction fee** is introduced. Information for exchanges and other services how to work with new fees: https://github.com/seredat/karbowanec/wiki/Dynamic-transaction-minimum-fee

Pools operating **'cryptonote-forknote-pool'** or compatible software should update Node-Cryptonote-Util to this version: https://github.com/aivve/node-cryptonote-util. The reference pool software is here: https://github.com/Karbovanets/karbo-pool.

Pools operating **'cryptonote-nodejs-pool'** should _change config on hardfork height_. The changes in config are:
```
"daemonType": "default",
"cnAlgorithm": "cryptonight",
"cnVariant": 0,
"cnBlobType": 0,
```
The example of Karbo config is here: https://github.com/Karbovanets/cryptonote-nodejs-pool/blob/master/config_examples/karbo.json