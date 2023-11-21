Non-standard elliptic curve, based on secp256k1, with non-standard dummy generator:
```
+---------+-------------------------------------------------------------------------+
| p-value |   7fffff ffffffff ffffffff ffffffff ffffffff ffffffff fffffffe ffffaa47 |
| b-value |                                                                       3 |
| n-value |   7fffff ffffffff ffffffff ffffffff ff0a52e3 dbf3c18e 5683d5c6 597d8899 |
+---------+-------------------------------------------------------------------------+
| x-value |    7ffff ffffffff ffffffff ffffffff ffffffff ffffffff ffffffff effffaa3 |
| y-value |   39ffff ffffffff ffffffff ffffffff ffffffff ffffffff ffffffff 8bffd928 |
+---------+-------------------------------------------------------------------------+
| (G/2).x |                                                                       1 |
| (G/2).y |                                                                       2 |
+---------+-------------------------------------------------------------------------+
```
Sage code for testing half of the generator:
```
p=0x7ffffffffffffffffffffffffffffffffffffffffffffffffffffeffffaa47
K=GF(p)
a=K(0)
b=K(3)
E=EllipticCurve(K,(a,b))
G=E(0x7ffffffffffffffffffffffffffffffffffffffffffffffffffffeffffaa3,0x39ffffffffffffffffffffffffffffffffffffffffffffffffffff8bffd928)
h=1
E.set_order(0x7fffffffffffffffffffffffffffffff0a52e3dbf3c18e5683d5c6597d8899*h)
d=0x3fffffffffffffffffffffffffffffff852971edf9e0c72b41eae32cbec44d
print(hex(d))
P=d*G
print(hex(P[0]),hex(P[1]))
```
Sage code for finding the generator:
```
p=0x7ffffffffffffffffffffffffffffffffffffffffffffffffffffeffffaa47
modulo_root=(p+1)/4
x=0
b_value=3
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