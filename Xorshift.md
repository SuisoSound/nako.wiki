## Xorshiftとは

> Xorshiftは疑似乱数列生成法の1つである
> 演算が排他的論理和とビットシフトのみであるため高速である

とても簡単に、かなりのランダム性を持った乱数列が生成できるらしい。

```
定数 XORSHIFT_SEED = 2463534242 //シード値
定数 XORSHIFT_MAX  = 2 ^ 32 - 1 //32bit整数の最大値

●Xorshift(seed):
    n = XORSHIFT_SEED + seed
    n = XOR(n, n << 13)
    n = XOR(n, n >>> 17)
    n = XOR(n, n << 5)
    n = n >>> 0
    nを戻す
```