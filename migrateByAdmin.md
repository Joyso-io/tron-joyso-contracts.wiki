# migrateByAdmin
* this function can only send by admins 
* send the user's balance and to the new version contract

## inputs 
* inputs[0]: new contract address  
* inputs[i + 1]: gasFee
* inputs[i + 2]: data + v 
* inputs[i + 3]: r
* inputs[i + 4]: s 
* all information in a migrate: 
```
new contract address, gasFee, payment method, tokenId, userId, signature(r, s, v)
```
* all information user must sign in a withdraw:
```
new contract address, gasFee, payment method, tokenAddress
```
* user sign 
```
keccak256(contract_address, gasFee, data', new contract_address)
```
```
data' = (data + v) remove (v, tokenId, userId) padding (tokenAddress)
data + v = 0x0181bfeb00000000000000011000000000000000000000000000000200000001
data'    = 0x0181bfeb0000000000000001DDe12a12A6f67156e0DA672be05c374e1B0a3e57
```

data + v:
```
0x0181bfeb00000000000000011000000000000000000000000000000200000001
```
|  |  | payment method | v |  | tokenId | userId |
|:------:|:--------:|:--------------:|:--:|:-------------:|:---------:|:---------:|
| 0x |  | 1 | 1 | 0000 .. 00000 | 0002 | 00000001 |
| index | 0 ... 22 | 23 | 24 |  | 52 ... 55 | 56 ... 63 |
| length | 22 | 1 | 1 | 27 | 4 | 8 |
 
### payment method 
0: ether 
1: joy token 
2: token 

### v
one of signature 

### tokenId 
### userId 
