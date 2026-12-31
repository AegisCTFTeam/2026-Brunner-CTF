- solved by @Cooku222

## 문제 개요

`kpiman`은 x86-64 ELF 실행 파일로, 직원 ID(문자열)를 입력받아 세 가지 검증 함수를 통과하면 "Productivity: 100%"와 함께 승진 코드(플래그)를 출력합니다. 

```
$ file kpiman
kpiman: ELF 64-bit LSB executable, x86-64, ... not stripped
```

스트립되지 않은 바이너리라 함수 이름과 심볼(`kpi_alpha`, `kpi_beta`, `kpi_gamma`, `synergy_table`, `calculateSynergy`, `measureVelocity`, `assessAlignment`)이 그대로 남아있어 분석이 수월했다.

## 1단계: 정적 분석

```bash
objdump -d -M intel kpiman > kpiman.disasm.txt
```

`main` 함수 로직 요약:

1. 표준 입력으로 문자열을 받는다 (`fgets`, 최대 256바이트).
2. 개행 문자를 제거한다 (`strcspn`).
3. **길이가 정확히 44(0x2c)바이트**여야 한다. 아니면 "Wrong badge length" 출력 후 종료.
4. 세 함수를 순서대로 호출하고 각각 0 또는 1을 반환받는다.
   - `calculateSynergy(input)`
   - `measureVelocity(input)`
   - `assessAlignment(input)`
5. 세 반환값의 합이 **정확히 3**(모두 통과)일 때만 100%와 함께 플래그를 출력한다.
   - 그 외에는 `합계 * 33`을 퍼센트로 출력한다 (`shl eax,5; add eax,edx` → `edx*33`).

즉 입력은 44바이트이며, 세 함수가 검사하는 구간으로 정확히 나뉜다.

| 함수 | 검사 인덱스 범위 | 길이 |
|---|---|---|
| `calculateSynergy` | 0 ~ 14 | 15바이트 |
| `measureVelocity` | 15 ~ 29 | 15바이트 |
| `assessAlignment` | 30 ~ 43 | 14바이트 |

15 + 15 + 14 = 44 → 길이 조건과 일치한다.

## 2단계: 각 검증 함수 분석

### `calculateSynergy` — XOR 검사

```c
for (i = 0; i <= 14; i++) {
    byte c = input[i] ^ ((i*7 + 42) & 0xFF);
    if (c != kpi_alpha[i]) return 0;
}
```

→ `input[i] = kpi_alpha[i] ^ ((i*7+42) & 0xFF)` 로 바로 역산 가능 (XOR은 자기 역함수).

### `measureVelocity` — 인접 바이트 합 검사

```c
for (i = 15; i <= 29; i++) {
    int s = input[i] + input[i-1];   // 두 바이트 값의 정수 합
    if (s != kpi_beta[i-15]) return 0;  // kpi_beta는 int 배열(15개)
}
```

→ `input[14]`(1단계 마지막 값)을 시작점으로 삼아,
`input[i] = kpi_beta[i-15] - input[i-1]` 체인을 순서대로 풀면 15바이트가 모두 결정된다.

### `assessAlignment` — 치환 테이블(룩업) 검사

```c
for (i = 30; i <= 43; i++) {
    if (synergy_table[input[i]] != kpi_gamma[i-30]) return 0;
}
```

`synergy_table`은 256바이트 배열로, 입력 바이트를 인덱스로 사용해 값을 찾는 구조다.
→ 테이블을 **역으로 뒤집어서** (`값 → 인덱스` 매핑) `kpi_gamma[k]`에 해당하는 인덱스를 찾으면 그것이 `input[30+k]`가 된다. (테이블이 1:1 치환이라 유일해).

## 3단계: 데이터 테이블 추출

`readelf -S kpiman`으로 `.rodata` 섹션의 가상주소(0x402000)와 파일 오프셋(0x2000) 매핑을 확인한 뒤, 파이썬으로 각 심볼 주소에서 직접 바이트를 읽었다.

```python
data = open('kpiman','rb').read()
base_vaddr, file_off = 0x402000, 0x2000
def addr_to_off(a): return file_off + (a - base_vaddr)

alpha   = data[addr_to_off(0x402020):][:15]          # kpi_alpha
beta    = struct.unpack('<15i', data[addr_to_off(0x402040):][:60])  # kpi_beta (int[15])
gamma   = data[addr_to_off(0x402080):][:14]          # kpi_gamma
synergy = data[addr_to_off(0x4020a0):][:256]         # synergy_table
```

## 4단계: 풀이 스크립트

```python
# 세그먼트 1: XOR 역산
seg1 = [alpha[i] ^ ((i*7+42) & 0xFF) for i in range(15)]

# 세그먼트 2: 합 체인 역산 (seg1[14]에서 시작)
prev = seg1[14]
seg2 = []
for k in range(15):
    cur = beta[k] - prev
    seg2.append(cur)
    prev = cur

# 세그먼트 3: 테이블 역매핑
inv = {}
for idx, val in enumerate(synergy):
    inv.setdefault(val, []).append(idx)
seg3 = [inv[gamma[k]][0] for k in range(14)]

flag = ''.join(chr(c) for c in seg1 + seg2 + seg3)
print(flag)
```

출력 결과:

```
brunner{y0ur_kp1s_ar3_n0t_l00king_gr8_buddy}
```

## 5단계: 검증

```bash
$ echo "brunner{y0ur_kp1s_ar3_n0t_l00king_gr8_buddy}" | ./kpiman
BrunnerCorp KPIman v3.1
Enter employee ID: Analyzing synergy...
Productivity: 100%. Finally, someone who gets it.
Promotion code: brunner{y0ur_kp1s_ar3_n0t_l00king_gr8_buddy}
```

100% 생산성 확인, 플래그 획득 성공.
