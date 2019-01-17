# matchTokenOrderByAdmin
* this function is used for token based pair (both side can be ERC20 token)
* the function can only send by admins
* one order needs to use 6 positions in input array
* this function needs at least 2 orders 
* the first order (inputs[0] ~ inputs[6]) is regarded as taker order 
* the remaining orders are regarded as maker order
  
## inputs 
* inputs[i]  : amount sell
* inputs[i+1]: amount buy
* inputs[i+2]: gas fee
* inputs[i+3]: data + v
* inputs[i+4]: r
* inputs[i+5]: s
* all information an order included: 
```
amount sell, amount buy, gas fee, maker fee, taker fee, 
nonce, joyPrice, isBuy, tokenSellId, tokenBuyId, userId, 
signature(r, s, v)
```
* all information in an order the user must sign: 
```
amount sell, amount buy, gas fee, maker fee, taker fee,
nonce, joyPrice, isBuy, tokenAddress, baseTokenAddress
``` 
* user sign 
```
keccak256(coontract_address, amountSell, amountBuy, gasFee, data', baseTokenAddress, joyPrice)
```
```
data' = ( data + v ) remove ( v, joyPrice, tokenSellId, tokenBuyId, userId ) padding ( tokenAddress )
data + v: 0x0181bfeb0014000a000000001000000000000000000000000000000200000001
data'   : 0x0181bfeb0014000a00000000DDe12a12A6f67156e0DA672be05c374e1B0a3e57
```
## data + v: 
```
0x0181bfeb0014000a000000001000000000000000000000000000000200000001
```
|  | nonce | taker fee | maker fee | ~~joyPrice~~ | isBuy | v | joyPrice | tokenSellId | tokenBuyId | userId |
|:------:|:--------:|:---------:|:---------:|:---------:|:-----:|:--:|:-----------------------:|:-----------:|:----------:|:---------:|
| 0x | 0181bfeb | 0014 | 000a | 0000000 | 0 | 1 | 00 ... 0 | 0000 | 0002 | 00000001 |
| index | 0 ... 7 | 8 ... 11 | 12 ... 15 | 16 ... 22 | 23 | 24 | 25 ... 47 | 48 ... 51 | 52 ... 55 | 56 ... 63 |
| length | 8 | 4 | 4 | 7 | 1 | 1 | 23 | 4 | 4 | 8 |

### nonce 
### taker fee
* range: 1~10000
* 1: 0.01%
* 10000: 100%
### maker fee
* range: 1~10000
* 1: 0.01%
* 10000: 100%
### joyPrice 
* 23 bytes: 
* range: 0 ~ 4951760157141521099596496895 (5 * 10 ** 27)
* 0: use baseToken to pay fee
* 1: a joyy equal (10 ** -12) baseToken
* MAX: a joyy equal (MAX * 10 ** 15) baseToken 
```
1 JOY = 10 ** 6 joyy
1 WBTC = 10 ** 8 wbtcc
if joyPrice = 1
    1 joyy = (10 ** -12) wbtcc
    10 ** -6 JOY = (10 ** -20) WBTC
    1 JOY = (10 ** -14) WBTC  
```
```
1 JOY = 10 ** 6 joyy
1 TWDT = 10 ** 18 twdtt
if joyPrice = 10 ** 27
    1 joyy = (10 ** 15) twdtt
    10 ** -6 JOY = (10 ** -3) TWDT
    1 JOY = (10 ** 3) TWDT 
```
### isBuy 
~~_NOTE: it's always 0 when send into the contract_~~
* spent baseToken to buy token → isBuy = 1
* spent token to buy baseToken → isBuy = 0

### v 
* one of signature (r, s, v)
### tokenSellId
### tokenBuyId
### userId