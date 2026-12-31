- solved by @Cooku222

```
from Crypto.Util.number import getPrime, bytes_to_long
import random

flag = b'brunner{?????????????????????????????????????????????}'
assert len(flag) == 54


p = getPrime(512)
print(p)

x = bytes_to_long(flag[0::3])
y = bytes_to_long(flag[1::3])
z = bytes_to_long(flag[2::3])

a, b, c = (random.randint(2, p) for _ in range(3))
d = (a*x + b*y + c*z) % p
print(a, b, c, d)
```

이 a,b,c를 각각 찢어서 일차다항식으로 만들어준다.
`ax+by+cz−kp=d`
으로 바꾸고 `LLL lattice reduction`으로 작은 x,y,z,k 복구하면 된다.

- Flag: `brunner{i_really_love_solving_equations_with_lattices}`
