# 📺 유튜브 북마크 (PWA)

유튜브 링크를 모아 폴더(재생목록)로 정리하고, **유튜브 공식 IFrame 플레이어**로 이어서 재생하는 모바일 우선 웹앱입니다.
서버가 없고 모든 데이터는 브라우저 `localStorage`에만 저장됩니다. **다운로드·음원 추출·우회 기능은 없습니다.**

- 주소: https://winy2-dotcom.github.io/mongle-land/yt-box/
- 구성: `index.html`(앱 본체, 단일 파일) · `manifest.webmanifest` · `icon-192.png` · `icon-512.png`

## 기능

### 1. 재생 (공식 YouTube IFrame Player API)
- `youtube.com/iframe_api` 공식 임베드로 재생 (`https://www.youtube.com/embed/…` 계열 플레이어)
- 재생목록 이어서 재생(영상이 끝나면 `onStateChange → ENDED`로 다음 곡 자동 재생)
- 이전 / 재생·일시정지 / 다음, **셔플**, **반복(없음 → 전체 반복 → 한 곡 반복)**, **재생 속도(0.75x / 1.0x / 1.25x / 1.5x, `setPlaybackRate`)**
- 재생 위치 막대(드래그 탐색, `seekTo`), 현재 시간 / 전체 길이
- 영상을 고르면 유튜브 임베드가 시작되기 전까지 썸네일 위에 "영상 불러오는 중…" 커버를 보여 줌
- 임베드가 막힌 영상(오류 101/150 등)은 이유를 토스트와 커버로 안내

### 2. 추가 · 검색
- **링크/ID 붙여넣기**: `watch?v=`, `youtu.be/`, `shorts/`, `embed/`, `live/`, 11자리 영상 ID 모두 인식
- 유튜브 **oEmbed**(`https://www.youtube.com/oembed?url=…&format=json`)로 제목·채널을 자동으로 채우고, 썸네일은 `https://i.ytimg.com/vi/{ID}/hqdefault.jpg`
  - oEmbed가 실패하거나 막히면 제목을 직접 적도록 안내하고 그대로 추가 가능
  - 저장 전에 제목을 직접 고치고 폴더를 고를 수 있음
- **유튜브에서 검색해서 찾기**: 검색어를 `https://www.youtube.com/results?search_query=…` 로 인코딩해 `검색 열기 ↗` 버튼(또는 Enter)으로 새 탭에서 엶
- **고급(선택) — 내 YouTube API 키로 앱 안 검색**: 접이식 설정에 사용자 키를 넣으면(이 브라우저 `localStorage`에만 저장, 백업 파일·소스코드에 없음) YouTube Data API v3 `search?part=snippet&type=video&maxResults=10`으로 검색해 썸네일 카드와 `＋ 보관함 추가` / `▶ 바로 재생` 버튼을 보여 줌

### 3. 폴더 · 재생목록
- 기본 폴더 4개: `기본 보관함`, `출퇴근·음악`, `하리·가족`, `나중에 보기` (영상은 비어 있는 상태로 시작)
- 폴더 만들기 / 이름 변경 / 삭제(안의 영상은 다른 폴더로 이동)
- 폴더 필터 칩(개수 표시), 영상별 ⋮ 메뉴에서 **바로 재생 · 폴더 이동 · 위로/아래로(순서 변경) · 제목 수정 · 삭제**

### 4. 백업 · 복원
- **JSON 내보내기**(`yt-box-backup-YYYYMMDD.json`) / **JSON 가져오기**(덮어쓰기 확인 후 복원)
- 백업에는 폴더·영상·설정만 들어가고 API 키는 들어가지 않음

### 5. PWA
- `manifest.webmanifest` (`display: standalone`, `start_url: /mongle-land/yt-box/`, 테마 색 `#0b0b0f`) — Android Chrome에서 홈 화면에 추가하면 앱처럼 열림
- PC에서도 화면 가운데 440px 모바일 프레임으로 보임

## 이용 안내
- 재생은 유튜브 공식 임베드 플레이어만 사용하며, 다운로드·음원 추출 기능은 제공하지 않습니다.
- 제목·채널은 유튜브 oEmbed, 앱 안 검색은 사용자가 직접 넣은 YouTube Data API v3 키로만 동작합니다.
