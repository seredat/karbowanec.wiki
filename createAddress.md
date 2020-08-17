The **createAddress** method creates an additional address in your wallet. 

### Request Format

JSON-RPC
``````javascript
{  
   "method":"createAddress"
}
```
 
Request Details:

| Argument       | Mandatory | Description                                                                                                            | Format  | 
|----------------|-----------|------------------------------------------------------------------------------------------------------------------------|---------|
| spendSecretKey | No        | Private spend key. If secretSpendKey was specified, RPC Wallet creates spend address                                   | string  |
| spendPublicKey | No        | Public spend key. If publicSpendKey was specified, RPC Wallet creates view address                                     | string  |


### Response Format:

JSON-RPC
```javascript
{
    "jsonrpc": "2.0",
    "result": {
        "address": "ccx7L59nUL2jWiyGwfrjZYc21yVcBmHMEbJnhvqC47QbFXZxtV96WaxYLaAhRjv4qwMBzwGakB6VeGWfV9ZZvkAu8j2efKjZzA"
    }
}
```

Response Details:

| Argument | Description     | Format | Example                                                                                         |
|----------|-----------------|--------|-------------------------------------------------------------------------------------------------|
| address  | Created address | string | KfXkT5VmdqmA7bWqSH37p87hSXBdTpTogN4mGHPARUSJaLse6jbXaVbVkLs3DwcmuD88xfu835Zvh6qBPCUXw6CHK8koDCt |
