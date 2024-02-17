```
index=previous_prime((2^256-2^32)//6)
p=6*index+1
while not is_prime(p) or ((p%4 != 3) and (p%8 != 5)):
    index=previous_prime(index)
    p=6*index+1
is_running=True
while is_running:
    b_value=3
    n=4
    while (not is_prime(n)) and (b_value<9):
        P=GF(p)
        aP=P(0x0)
        bP=P(b_value)
        curve=EllipticCurve(P,(aP,bP))
        n=curve.order()
        if is_prime(n):
            print("success: p="+hex(p)+", b="+hex(b_value)+", n="+hex(n))
            print("index="+hex(index))
            is_running=False
        else:
            b_value+=2
    if not is_prime(n):
        print("failed: p="+hex(p)+", index="+hex(index))
        index=previous_prime(index)
        p=6*index+1
        while not is_prime(p) or ((p%4 != 3) and (p%8 != 5)):
            index=previous_prime(index)
            p=6*index+1
```
Strongest example so far:
```
p=0xfffffffffffffffffffffffffffffffffffffffffffffffffffffffffa5a999f
b=0x3
n=0x100000000000000000000000000000001ecebbbe3d5814e4e8a59fa2210168a23
```
Factors:
```
p-1 = 2 * 3 * 19298681539552699237261830834781317975544997444273427339909597334652172485701
n-1 = 2 * 3 * 19 * 1015720081029089433540096359725332525034431481054297927502942223006463572889
```