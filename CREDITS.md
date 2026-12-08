# 동현텐™: 출처·이용 안내

## 게임의 뿌리

- 같은 수이거나 합이 10인 두 수를 지우는 게임은 모눈종이에 적어 하던 오래된 숫자 게임이다. Take Ten, Numberama, Seeds, Number Match 등 여러 이름으로 불린다([The World at Play](https://theworldatplay.com/en/number-match), [Numbers Game – Numberama (Google Play)](https://play.google.com/store/apps/details?id=com.kila.zahlenspielpro.lars)).
- 대각선 짝, Add·Hint 버튼, 오늘·이번 주·역대 최고 점수의 구성은 휴대전화 게임 「Matching Numbers」의 규칙 안내 화면을 참고했다.
- 점수 배분(붙은 짝 1, 떨어진 짝 4, 한 줄 10, 판 전체 150)은 널리 쓰이는 방식을 따랐다([Number Match: 10 or Pair! – Google Play](https://play.google.com/pc-store/games/details?id=free.elemob.classic.number.match.puzzle.games)).
- 동현텐은 위 게임들의 코드·그림·글·소리를 쓰지 않았다. 화면과 코드는 새로 만들었다. 동현텐은 그 제작사들과 관계가 없고 승인도 받지 않았다.

## 동현텐이 새로 만든 것

- 규칙 엔진(`src/engine.js`), 숫자 판 화면(`src/app.js`, `src/style.css`), 동현랭 Add·Hint 규약과 예제(`src/examples.js`), 시험(`qa/`), 문서.
- 동현랭 실행기(`src/donghyun.js`)는 [동현랭 저장소](https://github.com/Raspberry-Kim/donghyun-lang)의 v1.55을 고치지 않고 썼다.

## 이용 조건

- **동현텐 코드·문서:** MIT ([LICENSE](LICENSE)). 저작권 © 2026 김동현.
- **동현랭 실행기:** MIT ([licenses/DONGHYUN-MIT.txt](licenses/DONGHYUN-MIT.txt)).
- **글꼴:** Black Han Sans, Nanum Gothic Coding, Pretendard — SIL Open Font License 1.1 ([licenses](licenses/)).
- **띠의 ‘맅’ 글자:** 검은고딕에 없는 글자라, 같은 글꼴의 ㄹ·ㅣ·ㅌ 윤곽을 모아 만든 한 글자짜리 글꼴을 [동현맅](https://github.com/Raspberry-Kim/donghyun-lab25)에서 가져왔다(`fonts/DonghyunRit-Display.woff2`, SIL Open Font License 1.1).
