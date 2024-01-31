## Xorshiftとは

> Xorshiftは疑似乱数列生成法の1つである
> 演算が排他的論理和とビットシフトのみであるため高速である

らしい、Webに載っていたものをそのまま作った。

```
定数 XORSHIFT_SEED = 2463534242 //Xorshift乱数生成のシード値(適当)
定数 XORSHIFT_MAX  = 2 ^ 32 - 1 //32bit整数の最大値

NoiseSeed = 0 //ノイズのシード値

//(x, y)での傾きを、(ax, ay)の形式で戻す
//引数は整数である必要がある
●GetSlope(x, y):
    s = Xorshift(NoiseSeed + x)
    s = Xorshift(s + y)
    sx = Xorshift(s + X) % 20000 - 10000
    sy = Xorshift(sx + Y) % 20000 - 10000
    [sx / 10000, sy / 10000]を戻す

//一つの値をXorshiftして戻す
●Xorshift(seed):
    n = XORSHIFT_SEED + seed
    n = XOR(n, n << 13)
    n = XOR(n, n >>> 17)
    n = XOR(n, n << 5)
    n = n >>> 0
    nを戻す
```# 