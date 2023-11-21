Non-standard elliptic curve, based on secp256k1, with non-standard dummy generator:
```
+---------+-------------------------------------------------------------------------+
| p-value |   1fffff ffffffff ffffffff ffffffff ffffffff ffffffff fffffffe fffeed8f |
| b-value |                                                                       7 |
| n-value |   200000 00000000 00000000 00000000 02bd158f 86e2025f 1f9778e4 7cf7e981 |
+---------+-------------------------------------------------------------------------+
| x-value |   18ffff ffffffff ffffffff ffffffff ffffffff ffffffff ffffffff 37ff2996 |
| y-value |    42047 e263639d a5f246a1 6fdacc9a 2d3a1559 7a48e82c 21544650 cbe3c66e |
+---------+-------------------------------------------------------------------------+
| (G/2).x |                                                                       1 |
| (G/2).y |    92d52 d97893a6 f6ee193b 48b5f492 821644a4 40b1a7ef 6a6b8d1f 7ba20962 |
+---------+-------------------------------------------------------------------------+
```
Sage code for testing half of the generator:
```
p=0x1ffffffffffffffffffffffffffffffffffffffffffffffffffffefffeed8f
K=GF(p)
a=K(0)
b=K(7)
E=EllipticCurve(K,(a,b))
G=E(0x18ffffffffffffffffffffffffffffffffffffffffffffffffffff37ff2996,0x42047e263639da5f246a16fdacc9a2d3a15597a48e82c21544650cbe3c66e)
h=1
E.set_order(0x20000000000000000000000000000002bd158f86e2025f1f9778e47cf7e981*h)
d=0x100000000000000000000000000000015e8ac7c371012f8fcbbc723e7bf4c1
print(hex(d))
P=d*G
print(hex(P[0]),hex(P[1]))
```
Sage code for finding the generator:
```
p=0x1ffffffffffffffffffffffffffffffffffffffffffffffffffffefffeed8f
modulo_root=(p+1)/4
x=0
b_value=7
is_on_curve=False
while not is_on_curve:
    x_cube=(x*x*x)%p
    y_square=(x_cube+b_value)%p
    y=y_square.powermod(modulo_root,p)
    is_on_curve=(y.powermod(2,p)==y_square)
    print(is_on_curve,hex(x),hex(y))
    if not is_on_curve:
        x+=1
```