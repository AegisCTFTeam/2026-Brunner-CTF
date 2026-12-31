- solved by @Cooku222

`broadcast.py`는 9개의 전송(transmission)을 각각 36바이트(=288비트)로 인코딩한 뒤,
전송 `i`(0-indexed)를 **주파수(wavelength) `i+1`** (즉 1~9)에 실어 보냅니다. 

`bit_repetition_period = 100`이므로, 각 비트 위치 `j` (0~287)에 대해
`k = wavelength, 2*wavelength, 3*wavelength, ...`  (단, `k <= 100`)에서
그 전송의 `j`번째 비트를 계속 반복 송신합니다.

즉, 최종 출력 `smoab[j][k-1]`은 다음과 같습니다.

```
smoab[j][k-1] = Σ bits[i][j]   (i+1이 k의 약수인 모든 i에 대해, i는 0~8)
```

`total_broadcast.txt`는 288행(비트 위치) × 100열(k=1~100)의 숫자 행렬이며,
각 칸은 "그 k에서 겹쳐서 수신된 비트 개수(0~9)"를 나타냅니다. 여러 주파수의 신호가
같은 k에서 합쳐지기 때문에, 그냥 읽어서는 어떤 전송의 비트인지 알 수 없습니다.

## k = 1~9만 보면 충분

`k`에 기여하는 전송은 "`(i+1)`이 `k`의 약수"인 것들이다. 따라서 **`k`가 1부터 9까지인
구간만 보면**, k의 약수는 전부 1~9 범위 안에 들어오고, 새로 등장하는 약수는 항상
`k` 자기 자신 하나뿐입니다. (더 큰 약수는 아직 등장 안 했고, `k`보다 작은 약수들은
이미 이전 단계에서 다 구했기 때문.)

즉 다음과 같이 **순차적으로 소거(elimination)** 하면 9개 전송의 비트를 전부 복원할 수 있습니다.

| k | k의 1~9 약수 | 방정식 | 새로 구해지는 값 |
|---|---|---|---|
| 1 | {1} | v(1) = b0 | b0 |
| 2 | {1,2} | v(2) = b0+b1 | b1 = v(2)-b0 |
| 3 | {1,3} | v(3) = b0+b2 | b2 = v(3)-b0 |
| 4 | {1,2,4} | v(4) = b0+b1+b3 | b3 = v(4)-b0-b1 |
| 5 | {1,5} | v(5) = b0+b4 | b4 = v(5)-b0 |
| 6 | {1,2,3,6} | v(6) = b0+b1+b2+b5 | b5 = v(6)-b0-b1-b2 |
| 7 | {1,7} | v(7) = b0+b6 | b6 = v(7)-b0 |
| 8 | {1,2,4,8} | v(8) = b0+b1+b3+b7 | b7 = v(8)-b0-b1-b3 |
| 9 | {1,3,9} | v(9) = b0+b2+b8 | b8 = v(9)-b0-b2 |

(여기서 `bN`은 전송 N번의 해당 비트 위치 값, `v(k)`는 `total_broadcast.txt`의 k번째 열 값)

이 과정을 **288개 비트 위치 전부**에 대해 반복하면, 9개 전송 각각의 288비트(=36바이트)를
완전히 복원할 수 있습니다.

## 구현

```python
with open('total_broadcast.txt') as f:
    lines = f.read().splitlines()

bit_length = 288
bits = [[0]*bit_length for _ in range(9)]   # bits[i][j]

for j, row in enumerate(lines):
    vals = [int(c) for c in row]   # 100개 값, index0 = k=1
    known = [0]*9
    for w in range(1, 10):         # w = 새로 구할 wavelength
        k = w
        val = vals[k-1]
        divs = [d for d in range(1, 10) if w % d == 0 and d != w]
        s = sum(known[d-1] for d in divs)
        known[w-1] = val - s
    for i in range(9):
        bits[i][j] = known[i]

# 비트 -> 바이트 -> 문자
transmissions = []
for i in range(9):
    b = bits[i]
    chars = []
    for byte_idx in range(36):
        byte_bits = b[byte_idx*8:(byte_idx+1)*8]
        val = int("".join(map(str, byte_bits)), 2)
        chars.append(chr(val))
    transmissions.append("".join(chars))

for t in transmissions:
    print(t)
```

## 결과

9개 전송을 복원하면 아래와 같이 나온다 (미끼 문자열들이 섞여 있음):

```
hine bright like a diamond. Shine br
 takes the shot - and it goes in!! T
while other can-openers just open th
d. But in my opinion the even better
's going to be cloudy, but sunshine 
cause I'm happyyy. Clap along if you
brummer{...brrru-uuuuu-uuum-mmmm...}
brunner{Brunsviger_is_in_the_air_<3}
othello{Sikke_dog_en_dejlig_kage_:D}
```

`brunner{` 접두사를 가진 것이 진짜 플래그이며, 나머지는 `brummer{...}`, `othello{...}`
같은 함정(디코이) 텍스트입니다. 

- Flag: `brunner{Brunsviger_is_in_the_air_<3}`
