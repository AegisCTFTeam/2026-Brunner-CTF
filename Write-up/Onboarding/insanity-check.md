- solved by @Cooku222

https://ctf.brunnerne.dk/ 접속 후 f12 - 좌하단 텍스트가 바뀌면서 이상한 암호문 뜨는걸 확인할 수 있습니다.

자바스크립트를 개발자 도구로 뜯어보면 `view-source:https://ctf.brunnerne.dk/assets/index-L6VVYD0i.js` 에서 근거를 발견할 수 있다는 걸 확인할 수 있습니다.

![images](../../images/insanity-check-1.jpg)

![images](../../images/insanity-check-2.jpg)

- Flag: `brunner{you_weren't_insane_enough_to_do_this_two_years_in_a_row...right?}`
