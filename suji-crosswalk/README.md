# 🚦 수지구청 사거리 신호등 PWA

수지구청 사거리 횡단보도의 파란불·빨간불 시각을 계산하는 미니앱(`mini-apps/suji-crosswalk/index.html`)을 모바일 크롬에서 홈 화면에 추가해 앱처럼 쓰도록 옮긴 GitHub Pages PWA입니다.

- 주소: https://winy2-dotcom.github.io/mongle-land/suji-crosswalk/
- 기준 시각(180초 고정 주기): 아침 07:00~18:00 `07:23:47` 파란불 / `07:21:35` 빨간불, 저녁 18:00~07:00 `19:03:47` 파란불 / `19:01:35` 빨간불
- 구성: `index.html`, `manifest.json`, `sw.js`, 아이콘(`icon-192.png`, `icon-512.png`, `icon-512-maskable.png`, `apple-touch-icon.png`, `favicon.png`)
- 새 버전 배포 시 `sw.js`의 `CACHE_VERSION`을 올립니다.
- 모바일 크롬에서 열고 메뉴 → `홈 화면에 추가`를 누르면 standalone 앱으로 실행됩니다.
