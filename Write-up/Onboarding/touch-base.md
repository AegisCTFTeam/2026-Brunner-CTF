- solved by @Cooku222

1. 문자열 끝에 `==` 패딩이 붙어 있고, 알파벳/숫자/`+`/`/`로만 구성되어 있음 → **Base64 인코딩**임을 추측할 수 있습니다.
2. [CyberChef](https://gchq.github.io/CyberChef/)에서 `From Base64` 레시피를 적용하거나, 터미널에서 바로 디코딩:

   ```bash
   echo "YnJ1bm5lcnt0MHVjaDFuZ19iNHMzNjRfMTVfaDMxMTRfYjQ1M2QhfQ==" | base64 -d
   ```

3. 디코딩 결과:

   ```
   brunner{t0uch1ng_b4s364_15_h3114_b453d!}
   ```

- Flag: `brunner{t0uch1ng_b4s364_15_h3114_b453d!}`

("touching base64 is hella based!"라는 말장난 — "touch base"라는 관용구와 Base64 인코딩을 엮은 문제)
