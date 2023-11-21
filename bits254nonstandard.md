Non-standard elliptic curve, based on secp256k1, with non-standard dummy generator:
```
+---------+-------------------------------------------------------------------------+
| p-value | 3fffffff ffffffff ffffffff ffffffff ffffffff ffffffff fffffffe ffffcb27 |
| b-value |                                                                       7 |
| n-value | 3fffffff ffffffff ffffffff ffffffff 4dd7f06a 22aac8c9 be48eaff 33cf5ca5 |
+---------+-------------------------------------------------------------------------+
| x-value | 21ffffff ffffffff ffffffff ffffffff ffffffff ffffffff ffffffff 77ffe3eb |
| y-value |  6f893a4 cdb572a7 eff55eb1 b1bc5fc5 3febdd79 b225f24d 35e4c889 bcd645fc |
+---------+-------------------------------------------------------------------------+
| (G/2).x |                                                                       1 |
| (G/2).y | 324a4c33 6590ef5c f0c9308f 6997347b ebc31472 d9f5e8f2 4fc5495a 4cd360b1 |
+---------+-------------------------------------------------------------------------+
```
Sage code for testing half of the generator:
```
p=0x3ffffffffffffffffffffffffffffffffffffffffffffffffffffffeffffcb27
K=GF(p)
a=K(0)
b=K(7)
E=EllipticCurve(K,(a,b))
G=E(0x21ffffffffffffffffffffffffffffffffffffffffffffffffffffff77ffe3eb,0x6f893a4cdb572a7eff55eb1b1bc5fc53febdd79b225f24d35e4c889bcd645fc)
h=1
E.set_order(0x3fffffffffffffffffffffffffffffff4dd7f06a22aac8c9be48eaff33cf5ca5*h)
d=0x1fffffffffffffffffffffffffffffffa6ebf83511556464df24757f99e7ae53
print(hex(d))
P=d*G
print(hex(P[0]),hex(P[1]))
```
Sage code for finding the generator:
```
p=0x3ffffffffffffffffffffffffffffffffffffffffffffffffffffffeffffcb27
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