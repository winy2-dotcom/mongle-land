# MP3 올인원 (PWA)

MP3 변환 · 자르기 · 합치기를 한 화면에서 처리하는 웹앱입니다. 설치 없이 브라우저에서 동작하고, 안드로이드 홈 화면에 추가하면 앱처럼 전체 화면으로 열립니다.

- 주소: https://winy2-dotcom.github.io/mongle-land/mp3/
- 변환 엔진: [lamejs](https://cdnjs.cloudflare.com/ajax/libs/lamejs/1.2.1/lame.min.js) (CDN)
- 구성: `index.html`(앱 본체, 단일 파일) · `manifest.webmanifest`(standalone, 아이콘 192/512) · `icon-192.png` · `icon-512.png`

모든 처리는 브라우저 안에서만 이루어지고, 올린 파일은 서버로 전송되지 않습니다.
