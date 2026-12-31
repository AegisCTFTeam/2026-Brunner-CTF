- solved by @Cooku222

## 1. 파일 분석

먼저 주어진 바이너리의 종류를 확인합니다.

```bash
file go_go_budgetmaster
```

```
go_go_budgetmaster: ELF 64-bit LSB executable, x86-64, version 1 (SYSV),
statically linked, with debug_info, not stripped
```

- **정적 링크(statically linked)** + **디버그 심볼 존재(not stripped)** 인 Go 바이너리임을 확인.
- 심볼이 살아있다는 건 함수 이름(`main.main` 등)이 그대로 남아있어서 리버싱이 훨씬 쉬워진다는 뜻입니다.

## 2. 심볼 확인

```bash
nm go_go_budgetmaster | awk '{print $3}' | grep -E '^main\.'
```

```
main.main
```

`main` 패키지에 사용자 정의 함수가 `main.main` 하나만 남아있습니다. 라이선스 체크 로직 등 다른 헬퍼 함수들은 컴파일러가 전부 `main.main` 안으로 인라이닝한 것으로 보입니다. 즉, 로직 전체를 `main.main` 디스어셈블리 한 곳에서 찾아야 합니다.

## 3. `main.main` 디스어셈블

```bash
objdump -d --disassemble=main.main go_go_budgetmaster
```

디스어셈블리를 읽어보면 대략 다음과 같은 흐름입니다:

1. `os.Stdout`에 "Go Go License?" 같은 프롬프트 문자열을 출력 (`os.(*File).WriteString`)
2. `.rodata`에 있는 **40바이트 길이의 상수 문자열**의 포인터/길이를 스택에 저장
   ```
   lea 0x2aa2c(%rip),%rdx   # 4cc9e8 <go:string.*+0x74f8>
   mov $0x28,ecx            # 0x28 = 40 (길이)
   ```
3. `bufio.NewScanner(os.Stdin)` → `Scan()` → `Text()` 로 사용자 입력을 한 줄 읽음
4. `encoding/base64.StdEncoding.DecodedLen(...)` 로 디코딩 후 길이를 계산하고, `runtime.makeslice`로 버퍼 생성
5. `encoding/base64.(*Encoding).Decode(dst, src)` 호출
   - **src = 위에서 찾은 40바이트 상수 문자열** (사용자 입력이 아님!)
   - 즉, 바이너리 안에 **미리 박혀있는 정답을 base64로 인코딩해서 숨겨둔 것**입니다.
6. 디코딩된 결과와 사용자 입력을 `runtime.memequal`로 비교
7. 같으면 성공 메시지, 다르면 "Incorrect!" 출력

핵심은 **3번에서 발견한 40바이트 상수**가 정답(라이선스 키)을 base64로 인코딩해 숨겨둔 값이라는 점입니다.

## 4. `.rodata`에서 상수 추출

해당 상수는 주소 `0x4cc9e8`에 위치합니다. `objdump -s -j .rodata`로 섹션을 덤프한 뒤 해당 주소의 40바이트를 파이썬으로 파싱해서 뽑아냅니다.

```bash
objdump -s -j .rodata go_go_budgetmaster > rodata.txt
```

```python
# rodata.txt에서 주소 0x4cc9e8 기준 40바이트를 파싱
...
```

추출 결과:

```
YnJ1bm5lcntnMF9kM2MwbXAxbDNkX2cwX2Jycn0=
```

## 5. Base64 디코딩

```python
import base64
print(base64.b64decode('YnJ1bm5lcntnMF9kM2MwbXAxbDNkX2cwX2Jycn0='))
```

```
b'brunner{g0_d3c0mp1l3d_g0_brr}'
```

## 6. 정답

```
brunner{g0_d3c0mp1l3d_g0_brr}
```

이 문자열을 프로그램 실행 후 "라이선스 키" 입력 프롬프트에 그대로 입력하면, `runtime.memequal` 비교를 통과해 성공 분기로 진입합니다.
