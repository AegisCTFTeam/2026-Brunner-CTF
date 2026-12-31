- solved by @Cooku222

## 1. 문제 개요

주어진 파일:

- `bake.py` — 암/복호화 로직 (`flag`, `key`는 `secret.py`에 숨겨져 있어 알 수 없음)
- `unbaked_pi.txt` — 원주율 숫자 1000자리 (`pie` 변수로 사용)
- `baked_pie.txt` — 최종 암호문 (256자)

알려진 제약 조건:

- `len(key) == 64`
- `flag[:8] + flag[-1] == "brunner{}"` → 플래그는 `brunner{`로 시작하고 `}`로 끝남
- `base` 알파벳은 100자 (`assert len(base) == 100`)

암호화 파이프라인은 두 단계로 구성됩니다.

```
flag --(pie_crypt)--> text1 (128자) --(custom_ingredient, Feistel 16라운드)--> baked_pie.txt (256자)
```

## 2. 1단계: `pie_crypt` 분석

`pie_crypt`는 원주율 숫자열(`pie`)에서 두 자리씩 뽑아 "shift" 값을 만들고, 이를 평문 각 문자에 더하는 방식의 스트림 암호입니다. shift를 만드는 커서 `i`는 `key`의 각 문자 인덱스를 누적하며 이동합니다. `key`를 모르면 이 단계를 직접 풀 수 없기 때문에, 먼저 2단계(Feistel)를 공략해 `key`를 복원하는 전략을 세웠습니다.

## 3. 2단계: `custom_ingredient` (커스텀 Feistel) 분석

암호화 시 상태를 4개의 64자 블록 `(PL, PR, L, R)` (previous_left, previous_right, left, right)로 표현하면, 라운드 함수는 다음과 같이 정리됩니다:

```
PL' = L
PR' = R
L'  = PR
R'  = PL + PR + key      (모두 base-100 alphabet에서의 인덱스, mod 100 덧셈)
```

**핵심 관찰:** 이 연산은 64개의 문자 위치에 대해 **완전히 독립적으로(elementwise)** 작동합니다. 즉, 위치 `i`의 값은 다른 위치와 절대 섞이지 않으므로, 64개의 아주 작은 선형 시스템으로 쪼개서 풀 수 있습니다.

초기 상태는 `PL_0 = PR_0 = 0` ('A'의 base 인덱스), `L_0, R_0`는 `pie_crypt(flag, key)`의 결과인 미지수입니다.

이 재귀식을 16라운드 적용한 결과를 행렬로 표현하면:

```
state_16 = A^16 · [0, 0, L_0, R_0]^T + S · key   (S = Σ A^m, m=0..15)
```

실제로 행렬을 계산해보면:

- `PL_16 = 33·key mod 100`
- `PR_16 = 54·key mod 100`
- `L_16  = 13·L_0 + 21·R_0 + 33·key mod 100`
- `R_16  = 21·L_0 + 34·R_0 + 54·key mod 100`

## 4. Key 복원

`baked_pie.txt`(256자)를 64자씩 4블록으로 나누면 그대로 `PL_16, PR_16, L_16, R_16`의 실제 값(base 인덱스)이 됩니다.

- `PL_16 = 33·key mod 100`이고 `gcd(33, 100) = 1`이므로 **역원이 존재** → `key = PL_16 · 33⁻¹ mod 100`으로 브루트포스 없이 바로 계산.
- `PR_16 = 54·key mod 100` 식으로 검산 → 모든 위치에서 일치합니다. 

이렇게 64개 위치 전부에서 `key`의 각 문자를 정확히 복원했습니다:

```
A_key_can_be_strong_just_by_being_long..._sometimes_at_least_...
```

## 5. 중간 암호문(`text1`) 복원

`key`를 알았으니 남은 2×2 선형계는:

```
[L_0]   [34  79] [L_16 - 33·key]
[R_0] = [79  13] [R_16 - 54·key]   (mod 100)
```

여기서 계수 행렬 `[[13,21],[21,34]]`의 행렬식이 `13·34 - 21·21 = 1`이라 mod 100에서도 깔끔하게 역행렬이 존재합니다. 이를 통해 `pie_crypt(flag, key)`의 결과인 128자 `text1`을 완전히 복원했습니다.

## 6. 최종 복호화

복원한 `key`와 `text1`을 `pie_crypt(text1, key, decrypt=True)`에 넣어 원래 `flag`를 얻었습니다.

```python
flag = pie_crypt(text1, key, decrypt=True)
```

결과:

```
brunner{NB!:_Re-using_the_same_key_without_salting-and-hashing_risks_security_of_all_use-instances,_if_one_instance_leaks_info!}
```

`flag[:8] + flag[-1]`을 확인하면 `brunner{}`로 제약 조건과 정확히 일치합니다.
