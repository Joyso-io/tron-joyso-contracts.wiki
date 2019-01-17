# withdrawByAdmin
* this function can only send by admins 

## inputs 
* inputs[0]: amount  
* inputs[1]: gasFee
* inputs[2]: data + v 
* inputs[3]: r
* inputs[4]: s 
* all information in a withdraw: 
```
amount, gasFee, payment method, tokenId, userId, signature(r, s, v)
```
* all information user must sign in a withdraw:
```
amount, gasFee, payment method, tokenAddress
```
* user sign 
```
keccak256(contract_address, amount, gasFee, data')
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
|  | nonce |  | payment method | v |  | tokenId | userId |
|:------:|:--------:|:--------:|:--------------:|:--:|:-------------:|:---------:|:---------:|
| 0x | 0181bfeb | 00 .. 0  | 1 | 1 | 0000 .. 00000 | 0002 | 00000001 |
| index | 0 ... 7 |  | 23 | 24 |  | 52 ... 55 | 56 ... 63 |
| length | 8 | 21 | 1 | 1 | 27 | 4 | 8 |
### nonce 
It is used for preventing the hash conflict. Dont need to use it in the contract. 

### payment method 
0: ether 
1: joy token 
2: token 

### v
one of signature 

### tokenId 
### userId 
