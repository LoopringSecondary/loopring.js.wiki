# Loopring Protocol Javascript Library

**Development ongoing**

[npm 0.0.3](https://www.npmjs.com/package/loopring.js) [yarn 0.0.3](https://yarnpkg.com/en/package/loopring.js)
## Documentation

### keystore

#### decryptKeystoreToPkey(keystore,password)  

Decrypt keystore to private Key, support  presale,v1-unencrypted,v1-encrypted,

__Arguments__
- keystore: String - keystore content 
- password: String - password, if the keystore doesn't need a password, it's not required

__Returns__  
privateKey: Buffer

__Examples__

```js
const keystore = require('keystore')

const keystore = "{"version":3,"id":"da868a98-4dc6-483f-9f29-a735841d2058","address":"0x66727f5DE8Fbd651Dc375BB926B16545DeD71EC9","Crypto":{"ciphertext":"fb1959259d4743d7505d0a4626a42ab4dd609e319c3b0ab5a1d910e5b810d565","cipherparams":{"iv":"b791eb8a1575ecd7ba00a30fbf3fb51a"},"cipher":"aes-128-ctr","kdf":"scrypt","kdfparams":{"dklen":32,"salt":"0e13d8706231d5a09ef26dac379a635057167ba493011a1b9b23a6660ce4dc0d","n":1024,"r":8,"p":1},"mac":"68651d36a712457d78f4a62812bac26aa05b7c553f577038ccb9b7ad0c6685e7"}}"
const password = "111111111";
const privateKey = keystore.decryptKeystoreToPkey(keystore,password)  
````

#### pkeyToKeystore(pkey,password)   
Encrypt private key to keystore  

__Arguments__

- pkey: Buffer - private key 
- password:String|Buffer - password  

__Returns__  
keystore:Object - keystore

__Examples__

```js
const keystore = require('keystore');

const pKey = "07ae9ee56203d29171ce3de536d7742e0af4df5b7f62d298a0445d11e466bf9e";
const password = "111111111";
const keystoreContent = keystore.pkeyToKeystore(new Buffer(pKey,'hex'),password)
```

#### isKeystorePassRequired(keystore)
Check the keystore if a password is needed

__Arguments__
- keystore: String - keystore content  

__Returns__ 
- Boolean - true represents for password is needed ; false represents for password isn't needed.

## validator

### isValidPrivateKey(pkey)
 Validate privatekey
 
__Arguments__
- pkey: String|Buffer - private key

__Returns__ 
- Boolean - true or false

__Examples__ 

```js
const Validator = require('validator');

const validator = new Validator();
const privateKey = "07ae9ee56203d29171ce3de536d7742e0af4df5b7f62d298a0445d11e466bf9e";
validator.isValidPrivateKey(privateKey);
```

### isValidETHAddress(address)   
Validate ETH address

__Arguments__
- address: String - address in hex format, such as "0xB7CF09FfC58ef71B265858C71ebE1B44B09B5016"

__Returns__ 
- Boolean - true or false  

__Examples__ 

```js
const Validator = require('validator');

const validator = new Validator();
const address = "0xB7CF09FfC58ef71B265858C71ebE1B44B09B5016"
validator.isValidETHAddress(address);
```   

### isValidHex(str)
Validate hex string

__Arguments__

- str: String -  hex string  

__Returns__ 
- Boolean - true or false  

__Examples__ 
```js
const Validator = require('validator');

const validator = new Validator();
const hexString = "0x123"
validator.isValidHex(hexString);
```  
### isValidENSorEtherAddress(add) 
Validate the target if it's a legal address or ENS Address.   

__Arguments__

- add: String - address or ENS Address 

__Returns__ 
- Boolean - true or false  

__Examples__

```js
const Validator = require('validator');

const validator = new Validator();
const address = "0xB7CF09FfC58ef71B265858C71ebE1B44B09B5016"
const ensAdd = "loopring.eth"
validator.isValidENSorEtherAddress(address);
validator.isValidENSorEtherAddress(ensAdd);
```   
### isValidENSAddress(add)   
Validate add if it's a legal ENS Address  

__Arguments__  

- add:String - ENS address  

__Returns__ 
- Boolean - true or false  

__Examples__

```js
const Validator = require('validator');

const validator = new Validator();
const ensAdd = "loopring.eth"
validator.isValidENSAddress(ensAdd);
```   
### isValidENSName(ensName)

Validate ensName if it's a legal ENS name.  

__Arguments__  

- ensName:String - ENS name  

__Returns__ 
- Boolean - true or false  

__Examples__

```js
const Validator = require('validator');

const validator = new Validator();
const ensName = "loopring"
validator.isValidENSName(ensName);
```  
## wallet  

### generate()
Generate a new Wallet

__Examples__

```js
const Wallet = require('wallet');

const wallet = new Wallet();
wallet.generate()
```  
### setPrivateKey(privateKey)
Set private Key  

__Arguments__  

- privateKey:Buffer|String - private key  

__Examples__

```js
const Wallet = require('wallet');

const wallet = new Wallet();
const privateKey = "0x07ae9ee56203d29171ce3de536d7742e0af4df5b7f62d298a0445d11e466bf9e"
wallet.setPrivateKey(privateKey);
```   

### getAddress()
Get Address  

__Returns__  

- address:String - Address as hex string 

__Examples__

```js
const Wallet = require('wallet');

const wallet = new Wallet();
wallet.generate();
const address = wallet.getAddress();
```  

### toKeystore(password)
Encrypt to keystore   

__Arguments__

- password: String

__Returns__  

- keystore:Object - keystore

__Examples__

```js
const Wallet = require('wallet');

const wallet = new Wallet();
wallet.generate();
const password="111111111"
const keystore = wallet.toKeystore(password);
```   

## signer

### solSHA3(types, data)
Get hash of the data   

__Arguments__

- types: Array - Array of data types,such as [uint8, address]

- data:Array - Array of data  

__Returns__  

-hash: Buffer  

__Examples__ 

```js
const signer =  require('signer');

const types = ['unit8',address];
const data = [10,"0x52bc44d5378309EE2abF1539BF71dE1b7d7bE3b5"]

const hash = signer.solSHA3(types,data);

```   

### signEthTx(tx, privateKey)
Sign ETH tx  

__Arguments__

- tx:String - ETH Tx in JSON Format, {to,value,gasPrice,gasLimit,data,nonce,chainId }  
- privateKey: String - hex string   

__Returns__

- signed: String - signed tx as hex String

__Examples__

```js
const signer = require('signer');

const privateKey = "0x07ae9ee56203d29171ce3de536d7742e0af4df5b7f62d298a0445d11e466bf9e";
const  tx = {"gasPrice":"0x342770c00","gasLimit":"0x5208","to":"0x27d7124825C818F4A343BA62CFCFc331E6872A20","value":"0xde0b6b3a7640000","data":"0x","nonce":"0x0","chainId":1};
const signed = signer.signEthTx(tx, privateKey);
```   
### generateCancelOrderData(order)   

 Send ETH tx to loopring contract to cancel loopring order, this method can be used to generate ETH extra data.  
 
 __Arguments__
 
 - order:Object - order to be canceled, order should like this,   
 {  
    addresses: [owner, tokenS, tokenB],  
    orderValues: [amountS, amountB, timestamp, ttl, salt, lrcFee, amount],  
    buyNoMoreThanAmountB,  
    marginSplitPercentage,  
    v,  
    r,  
    s   
};   

    - owner: hex string, order owner address.
    - tokens: hex string,contract address of tokens.
    - tokenb: hex string,contract address of tokenb.
    - amounts: hex string, amount of tokens to pay.
    - amountb: hex string,amount of tokenb to buy.
    - timestamp: number, the corresponding timestamp of time when this order become avaliable.
    - ttl: number, the seconds of order duration.
    - salt: random number of account
    - lrcFee: hex string,max lrc fee to pay for this order.
    - amount: hex string, amount to cancel.
    - buyNoMoreThanAmountB: Boolean.
    - marginSplitPercentage: number,margin split percentage.
    - v - ECDSA signature parameter v.
    - r - ECDSA signature parameter r.
    - s - ECDSA signature parameter s.

__Returns__

- data: String - extra data as hex string  


__Examples__  

```js
const signer = require('signer');

const order = {
 addresses:["0x27d7124825C818F4A343BA62CFCFc331E6872A20","0x2956356cD2a2bf3202F771F50D3D14A367b48070","0xEF68e7C694F40c8202821eDF525dE3782458639f"],
 orderValues:["0x56ff12e967bae0000","0x20f5b1eaad8d800000",1506014710,"0xd2f00","0x1","0x5","0x56ff12e967bae0000"],
 buyNoMoreThanAmountB:false,
 marginSplitPercentage:"0x32",
 "v":28,
 "r":"37d465800e7b22b533d7be15b4034a67a31dff77c076ff8a4ba54aa26f4fddf2",
 "s":"05e2cc64f022201c25e076d98754ff0c7c2cea81d81a14a9af5798c95ce19b5c"
};
const extraData = signer.generateCancelOrderData(order);
```  
### generateCutOffData(timestamp)  
generate extra data of cutoff method, which used to set the cutoff.  

__Arguments__  

- timestamp: number or hex string in seconds  

__Returns__  

- data: hex string  

__Examples__  

```js
const signer =  require('signer');

const timestamp = "0x12345678";
const timestampinNum = 1512010226;

const data = signer.generateCutOffData(timestamp);
const _data = signer.generateCutOffData(timestampinNum);
``` 

### generateApproveData(address,amount)  
Generate extraData of approve method which used to set allowance.  

__Arguments__  

- address: ETH address  
- amount: hex string or number  

__Returns__  

- data: hex string  

__Examples__  

```js
const signer = require('signer');

const address = "0x887b9D52309f78787beF4CCdBfc9698b9c461f36";
const amount = "0x1234567890";
const data = signer.generateApproveData(address,amount);
```   

### generateWithdrawData(amount)  
Generate extraData of withdraw method which used to withdraw eth from WETH Contract.  

__Arguments__  

- amount: hex string or number  

__Returns__  

- data: hex string  

__Examples__  

```js
const signer = require('signer');

const amount = "0x1234567890";
const data = signer.generateWithdrawData(amount);
```  

### generateTransferData(address,amount)  
Generate extraData of transfer method which used to transfer token.  

__Arguments__  

- address: ETH address  
- amount: hex string or number  

__Returns__  

- data: hex string  

__Examples__  

```js
const signer = require('signer');

const address = "0x887b9D52309f78787beF4CCdBfc9698b9c461f36";
const amount = "0x1234567890";
const data = signer.generateTransferData(address,amount);
```   

### generateBalanceOfData(address)  
Generate extraData of balanceof method which used to query token balance.  

__Arguments__  

- address: ETH address  

__Returns__  

- data: hex string  

__Examples__  

```js
const signer = require('signer');

const address = "0x887b9D52309f78787beF4CCdBfc9698b9c461f36";
const data = signer.generateBalanceOfData(address);
```   

### generateAllowanceData(owner, spender)  
Generate extraData of allowance method which used to query token allowance.  

__Arguments__  

- owner: ETH address
- spender: ETH address

__Returns__  

- data: hex string  

__Examples__  

```js
const signer = require('signer');

const owner = "0x887b9D52309f78787beF4CCdBfc9698b9c461f36";
const spender = "0xa3E5FdDFEcd68e9732911A0eBBc1931b8b763b36";

const data = signer.generateAllowanceData(owner, spender);
```   

## order

### constructor  

__Arguments__ 

- data: Object.  
    - protocol : hex string, loopring contract address.
    - owner: hex string, order owner address.
    - tokens: hex string,contract address of tokens.
    - tokenb: hex string,contract address of tokenb.
    - amounts: hex string, amount of tokens to pay.
    - amountb: hex string,amount of tokenb to buy.
    - timestamp: number, the corresponding timestamp of time when this order become avaliable.
    - ttl: number, the seconds of order duration.
    - salt: random number of account
    - lrcFee: hex string,max lrc fee to pay for this order.
    - buyNoMoreThanAmountB: Boolean.
    - marginSplitPercentage: number,margin split percentage.

__Examples__

```js
const Order = require('order');

const data = {"protocol":"0x02a544b97709c764140b93b9e56d6ff88332c736","owner":"0x44b97fC8BeFE2CE2f2a776C648e33da4816B01f6","tokenS":"0x2956356cD2a2bf3202F771F50D3D14A367b48070","tokenB":"0xEF68e7C694F40c8202821eDF525dE3782458639f","amountS":"0x56ff12e967bae0000","amountB":"0x20f5b1eaad8d800000","timestamp":1506014710,"ttl":"0xd2f00","salt":"0x1","lrcFee":"0x5","buyNoMoreThanAmountB":false,"marginSplitPercentage":"0x32"}
const order = new Order(data);
```  

### sign(privatekey)
Sign loopring order

__Arguments__

- privateKey: Hex String or Buffer  

__Returns__

- signed : Object , raw order with r,s,v. 
    - protocol : hex string, loopring contract address.
    - owner: hex string, order owner address.
    - tokens: hex string,contract address of tokens.
    - tokenb: hex string,contract address of tokenb.
    - amounts: hex string, amount of tokens to pay.
    - amountb: hex string,amount of tokenb to buy.
    - timestamp: number, the corresponding timestamp of time when this order become avaliable.
    - ttl: number, the seconds of order duration.
    - salt: random number of account
    - lrcFee: hex string,max lrc fee to pay for this order.
    - buyNoMoreThanAmountB: Boolean.
    - marginSplitPercentage: number,margin split percentage.
    - v - ECDSA signature parameter v.
    - r - ECDSA signature parameter r.
    - s - ECDSA signature parameter s.

__Examples__

```js
const Order = require('order');

const data = {"protocol":"0x4c44d51cf0d35172fce9d69e2beac728de980e9d","owner":"0x66727f5DE8Fbd651Dc375BB926B16545DeD71EC9","tokenS":"0x2956356cD2a2bf3202F771F50D3D14A367b48070","tokenB":"0xEF68e7C694F40c8202821eDF525dE3782458639f","amountS":"0xde0b6b3a7640000","amountB":"0xde0b6b3a7640000","timestamp":1511859510502,"ttl":864000,"salt":148535423875613340,"lrcFee":"0x71afd498d0000","buyNoMoreThanAmountB":true,"marginSplitPercentage":11}
const order = new Order(data);
const privateKey="0x07ae9ee56203d29171ce3de536d7742e0af4df5b7f62d298a0445d11e466bf9e";
const signedOrder = order.sign(privateKey);
```


### cancel(amount,privateKey)

Generate extra data of cancel order, order may be signed order or raw order.

__Arguments__   

- amount: hex string or number. amount to cancel, if this amount is not smaller than order amount, then the order will be canceled totally.  
- privateKey: hex string   

__Returns__   

- data :Hex string  

__Examples__   

```js
const Order =  require('order');

const data = {"protocol":"0x4c44d51cf0d35172fce9d69e2beac728de980e9d","owner":"0x66727f5DE8Fbd651Dc375BB926B16545DeD71EC9","tokenS":"0x2956356cD2a2bf3202F771F50D3D14A367b48070","tokenB":"0xEF68e7C694F40c8202821eDF525dE3782458639f","amountS":"0xde0b6b3a7640000","amountB":"0xde0b6b3a7640000","timestamp":1511859510502,"ttl":864000,"salt":148535423875613340,"lrcFee":"0x71afd498d0000","buyNoMoreThanAmountB":true,"marginSplitPercentage":11}

const order = new Order(data);
const privateKey = "0x07ae9ee56203d29171ce3de536d7742e0af4df5b7f62d298a0445d11e466bf9e";
const amount= "0x1234";
const data = order.cancel(amount,privateKey); 
```   

## relay 


### getTransactionCount(add, tag)
Get ETH tx count   

__Arguments__

- add : hex string   
- tag : string, one of "latest","earliest","pending". default is "latest".   
__Returns__

- count: string, such as "0x1"   

__Examples__

```js
const Relay = require('relay');

const host = "http://127.0.0.1:8545";
const relay = new Relay(host);
const address = "0xa3E5FdDFEcd68e9732911A0eBBc1931b8b763b36";
const count =  relay.getTransactionCount(address);
```   

 ### getAccountBalance(add, tag)
Get the ETH balance  of ETH address 

__Arguments__

- add : hex string   
- tag : string, one of "latest","earliest","pending". default is "latest".   
__Returns__

- count: string, such as "0x1"   

__Examples__

```js
const Relay = require('relay');

const host = "http://127.0.0.1:8545";
const relay = new Relay(host);
const address = "0xa3E5FdDFEcd68e9732911A0eBBc1931b8b763b36";
const count =  relay.getAccountBalance(address);
```  
### call(data,tag)

Ethereum Jsonrpc [eth_call](https://github.com/ethereum/wiki/wiki/JSON-RPC#eth_call)  method 

__Arguments__  

- data: Object, see Ethereum Jsonrpc [data argument of eth_call](https://github.com/ethereum/wiki/wiki/JSON-RPC#eth_call)
- tag : string, one of "latest","earliest","pending". default is "latest".   

__Returns__ 

DATA - the return value of executed contract.   

__Examples__

```js
 const Relay = require('relay');

const host = "http://127.0.0.1:8545";
const relay = new Relay(host);
const contract = "0xa3E5FdDFEcd68e9732911A0eBBc1931b8b763b36";
const extraData = "0x12345678"
const data = {
    to:contract,
    data:extraData
}
const result = relay.call(data);
```
### generateTx(rawTx,privateKey)

Generate ETH tx and sign tx.

__Arguments__

- rawTx: Object  
  
    - to: The address the transaction is directed to.
    - gasLimit: Integer of the gas provided for the transaction execution. 
    - gasPrice: Integer of the gasPrice used for each paid gas
    - value:  Integer of the value send with this transaction
    - nonce: (Optional) ETH address nonce, may query from ETH main network
    - chainId:(Optional) ETh chinaId,defalut is 1
    - data:Hash of the method signature and encoded parameters. For details see [Ethereum Contract ABI](https://github.com/ethereum/wiki/wiki/Ethereum-Contract-ABI)
- privateKey: hex string, the privatekey of the corresponding address.  


__Returns__  

- Tx: Object 
    - tx: Object, as rawTx in Arguments, but with nonce and chinaId
    - signedTx: hex string, signed tx of the corresponding tx.
    
__Examples__  

```js
const Relay = require('relay');

const host = "http://127.0.0.1:8545";
const relay = new Relay(host);
const privateKey = "0x07ae9ee56203d29171ce3de536d7742e0af4df5b7f62d298a0445d11e466bf9e";
const rawTx = {"gasPrice":"0x342770c00","gasLimit":"0x5208","to":"0xeFf1411787065439d039161c5D5A7e728b016299","value":"0xde0b6b3a7640000","data":"0x","nonce":"0x0","chainId":1}
relay.generateTx(rawTx, priavteKey)
```   

### sendSignedTx(tx)   
send signed tx

__Arguments__   

- tx: hex string, signed Tx.

__Returns__  

- DATA, 32 Bytes - the transaction hash, or the zero hash if the transaction is not yet available.  

__Examples__   

```js
const Relay = require('relay');

const relay =  new Relay("http://127.0.0.1:8545");
const signedTx = "0xf86c80850342770c008252089444b97fc8befe2ce2f2a776c648e33da4816b01f6880de0b6b3a76400008026a0cd508ca588ed4615e353efb8c31c0b2b1f28e51aeeb78439937e7204844c6991a03479b64d2f09a5df074a74acdf7c56edccd30a930d6bd8e26416710cce0cbf01";
const txHash = relay.sendSignedTx(signedTx);
```  

### getTokenBalance(token, add, tag) 
Query the add's token balance.   

__Arguments__  

- token: contract address of the token.
- add: address.
- tag: string, one of "latest","earliest","pending". default is "latest".   
__Returns__  

-DATA : token balance.

__Examples__ 

```js
const Relay = require('relay');

const relay =  new Relay("http://127.0.0.1:8545");
const token = "0xEF68e7C694F40c8202821eDF525dE3782458639f";
const add = "0x549f070D6c18bEf6F23C06f8257612253604E6Bd";
relay.getTokenBalance(token,add);
```   

### getTokenAllowance(token, owner, spender, tag) 
Query  token allowance owner to spender.   

__Arguments__  

- token: contract address of the token.
- owner: address.
- spender: address.
- tag: string, one of "latest","earliest","pending". default is "latest".   
__Returns__  

-DATA : token balance.

__Examples__ 

```js
const Relay = require('relay');

const relay =  new Relay("http://127.0.0.1:8545");
const token = "0xEF68e7C694F40c8202821eDF525dE3782458639f";
const owner = "0x549f070D6c18bEf6F23C06f8257612253604E6Bd";
const spender="0xE7001a0D082D68f795B6fcB78d3C84a08BB8CFf8";
relay.getTokenAllowance(token,owner,spender);
```   

### submitLoopringOrder(order)
Submit loopring order   

__Arguments__  

- order: Object 
    - protocol : hex string, loopring contract address.
    - owner: hex string, order owner address.
    - tokens: hex string,contract address of tokens.
    - tokenb: hex string,contract address of tokenb.
    - amounts: hex string, amount of tokens to pay.
    - amountb: hex string,amount of tokenb to buy.
    - timestamp: number, the corresponding timestamp of time when this order become avaliable.
    - ttl: number, the seconds of order duration.
    - salt: random number of account
    - lrcFee: hex string,max lrc fee to pay for this order.
    - buyNoMoreThanAmountB: Boolean.
    - marginSplitPercentage: number,margin split percentage.
    - v - ECDSA signature parameter v.
    - r - ECDSA signature parameter r.
    - s - ECDSA signature parameter s. 

__Returns__

String - The order hash.  

__Examples__

```js
const Relay = require('relay');

const relay= new Relay('http://127.0.0.1:8545');

const order = { protocol: '0x4c44d51cf0d35172fce9d69e2beac728de980e9d',
owner: '0x66727f5DE8Fbd651Dc375BB926B16545DeD71EC9',
tokenS: '0x2956356cD2a2bf3202F771F50D3D14A367b48070',
tokenB: '0xEF68e7C694F40c8202821eDF525dE3782458639f',
amountS: '0xde0b6b3a7640000',
amountB: '0xde0b6b3a7640000',
timestamp: 1511859510502,
ttl: 864000,
salt: 148535423875613340,
lrcFee: '0x71afd498d0000',
buyNoMoreThanAmountB: true,
marginSplitPercentage: 11,
v: 27,
r: '0x4376535f957f15ef1a45e6a0a4320c5ce6b074919bc867dc672ae2eeb8e60d39',
s: '0x044070476b3100a3d6ced327ec84ab70662fa8f3b8e5e27e89f9d9ab9780d58f' };

const hash = relay.submitLoopringOrder(order);
```   

### cancelLoopringOrder(rawTx, privateKey)

Cancel loopring order.

__Arguments__  

- rawTx: Object 
    - to: The address the transaction is directed to.
    - gasLimit: Integer of the gas provided for the transaction execution. 
    - gasPrice: Integer of the gasPrice used for each paid gas
    - value:  Integer of the value send with this transaction
    - nonce: (Optional) ETH address nonce, may query from ETH main network
    - chainId:(Optional) ETh chinaId,defalut is 1
    - data:Hash of the method signature and encoded parameters. For details see [Ethereum Contract ABI](https://github.com/ethereum/wiki/wiki/Ethereum-Contract-ABI)   

__Returns__

- Hash -- Tx Hash  

__Examples__

```js
const Relay = require('relay');


const relay = new Relay('http://127.0.0.1:8545');

const rawTx = {"to":"0x02a544b97709c764140b93b9e56d6ff88332c736","gasPrice":"0x342770c00","gasLimit":"0x14820","value":"0x0","data":"0x47a99e43000000000000000000000000eff1411787065439d039161c5d5a7e728b0162990000000000000000000000002956356cd2a2bf3202f771f50d3d14a367b48070000000000000000000000000ef68e7c694f40c8202821edf525de3782458639f0000000000000000000000000000000000000000000000056ff12e967bae0000000000000000000000000000000000000000000000000020f5b1eaad8d8000000000000000000000000000000000000000000000000000000000000059c3f5f600000000000000000000000000000000000000000000000000000000000d2f00000000000000000000000000000000000000000000000000000000000000000100000000000000000000000000000000000000000000000000000000000000050000000000000000000000000000000000000000000000056ff12e967bae000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000032000000000000000000000000000000000000000000000000000000000000001c33376434363538303065376232326235333364376265313562343033346136373035653263633634663032323230316332356530373664393837353466663063","nonce":"0x0","chainId":1};
const privateKey = "0x07ae9ee56203d29171ce3de536d7742e0af4df5b7f62d298a0445d11e466bf9e";
const orderHash = relay.cancelLoopringOrder(rawTx,privatekey);
```   

### getOrders(filter)

Query orders, [see detail](https://github.com/Loopring/relay/blob/master/JSONRPC.md#loopring_getorders)

__Arguments__
- filter: Object
    - market: string (Optional), such as "LRC-WETH". 
    - address: string(Optional), ETH address.  
    - status: string(Optional), one of "ORDER_NEW","ORDER_PARTIAL","ORDER_FINISHED","ORDER_CANCEL","ORDER_CUTOFF".  
    - pageIndex: number(Optional), page number, default is 1
    - pageSize: number(Optional), page size, default is 50.
    - contractVersion: string(Optional), contract version.   

__Returns__

- orders: object   

__Examples__  

```js
const Relay =  require('relay');

const relay =  new Relay('http://127.0.0.1:8545');
const contractVersion="0.0.3"
const orders = relay.getOrders({contractVersion});
```   

### getDepth(filter)
 Get depth and accuracy by token pair   
 
 __Arguments__
 
 - filter: Object 
    - market: string (Optional), such as "LRC-WETH". 
    - pageIndex: number(Optional), page number, default is 1
    - pageSize: number(Optional), page size, default is 50.
    - contractVersion: string(Optional), contract version.   

__Returns__  

 