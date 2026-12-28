# 9초 MP3 (PWA)

영상에서 지정한 시점부터 딱 9초만 뽑아 MP3로 저장하는 웹앱입니다. 설치 없이 브라우저에서 동작하고, 안드로이드 홈 화면에 추가하면 앱처럼 전체 화면으로 열립니다.

- 주소: https://winy2-dotcom.github.io/mongle-land/mp3/
- 흐름: ① 영상 고르기 → ② 미리보기에서 시작 시점 지정 → ③ 9초 MP3 만들기 → 저장
- 고정값: 9초(완성 MP3 기준, 원본은 시작 시점부터 9.45초 구간을 1.05배속으로 사용) · 1.05배속 · 페이드 없이 그냥 끊기 · 320kbps
- 파일명: 뻐꾸기·올빼미처럼 새·동물·자연 이름에서 자동으로 랜덤 지정(작은 "다른 이름" 버튼으로 다시 뽑기)
- 변환 엔진: [lamejs](https://cdnjs.cloudflare.com/ajax/libs/lamejs/1.2.1/lame.min.js) (CDN)
- 구성: `index.html`(앱 본체, 단일 파일) · `manifest.webmanifest`(standalone, 아이콘 192/512) · `icon-192.png` · `icon-512.png`

모든 처리는 브라우저 안에서만 이루어지고, 올린 파일은 서버로 전송되지 않습니다.
