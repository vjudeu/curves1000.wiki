Sage code for exploring both curves at the same time:
```
p=0xfffffffffffffffffffffffffffffffeffffac73
p2=0xfffffffffffffffffffffffffffffffffffffffffffffffffffffffefffffc2f
modulo_root=(p+1)/4
modulo_root2=(p2+1)/4
x=0x48ce563f89a0ed9414f5aa28ad0d96d6795f9c62
x2=0x48ce563f89a0ed9414f5aa28ad0d96d6795f9c62
b_value=7
b_value2=7
is_on_curve=False
is_on_curve2=False
while not is_on_curve or not is_on_curve2:
    x_cube=(x*x*x)%p
    x_cube2=(x2*x2*x2)%p2
    y_square=(x_cube+b_value)%p
    y_square2=(x_cube2+b_value2)%p2
    y=y_square.powermod(modulo_root,p)
    y2=y_square2.powermod(modulo_root2,p2)
    is_on_curve=(y.powermod(2,p)==y_square)
    is_on_curve2=(y2.powermod(2,p2)==y_square2)
    if is_on_curve:
        y_negative=(p-y)
        if y_negative<y:
            y=y_negative
    if is_on_curve2:
        y_negative2=(p2-y2)
        if y_negative2<y2:
            y2=y_negative2
    print(is_on_curve,hex(x),hex(y))
    print(is_on_curve2,hex(x2),hex(y2))
    if not is_on_curve or not is_on_curve2:
        x+=2^160
        x2+=2^160
```