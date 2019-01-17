# cancelByAdmin
* this function can only send by admins 
* is used to update the user nonce on the chain 

## inputs 
* inputs[0]: gasFee  
* inputs[1]: dataV
* inputs[2]: r
* inputs[3]: s 
* all information in a cancel: 
```
gasFee, nonce, payment method, userId, signature(r, s, v)
```
* all information user must sign in a withdraw:
```
gasFee, nonce, payment method
```
* user sign 
```
keccak256(contract_address, gasFee, data')
```
```
data' = (data + v) remove (v, userId) padding (0)
data + v = 0x0181bfeb00000000000000011000000000000000000000000000000000000001
data'    = 0x0181bfeb00000000000000010000000000000000000000000000000000000000
```

data + v:
```
0x0181bfeb00000000000000011000000000000000000000000000000200000001
```
|  | nonce |  | payment method | v |  | userId |
|:------:|:--------:|:--------:|:--------------:|:--:|:-------------:|:---------:|
| 0x | 0181bfeb | 00 .. 0  | 1 | 1 | 0000 .. 00000 | 0002 | 00000001 |
| index | 0 ... 7 |  | 23 | 24 |   | 56 ... 63 |
| length | 8 | 21 | 1 | 1 | 31 | 8 |
### nonce 

### payment method 
0: ether 
1: joy token 
2: token 

### v
one of signature 

### userId 
