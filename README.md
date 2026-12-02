# 우리 집 책장 · 독서기록

아이 독서기록, 매일 감사일기, 우리 집 책장(보유 도서·회독)을 한 페이지에 담은 기록장입니다.
설치 없이 브라우저에서 열리고, 안드로이드 Chrome에서는 **홈 화면에 추가**해 앱처럼 쓸 수 있습니다.

## 홈 화면에 추가 (안드로이드 Chrome)

1. Chrome에서 아래 주소를 엽니다.
   `https://swanviolin813-ctrl.github.io/kids-reading-log/`
2. 오른쪽 위 `⋮` 메뉴 → **홈 화면에 추가**(또는 **앱 설치**)를 누릅니다.
3. 홈 화면의 ‘독서기록’ 아이콘으로 바로 열립니다. 주소창 없이 전체 화면으로 뜹니다.

## 기록은 어디에 저장되나요

- 모든 기록은 그 기기 브라우저의 `localStorage`에만 저장됩니다. 서버로 보내지 않습니다.
  - `kidsReadingLog.v1` — 독서기록
  - `kidsGratitudeLog.v1` — 감사일기
  - `kidsBookshelf.v1` — 우리 집 책장
- 기기를 바꾸거나 브라우저 데이터를 지우면 기록이 사라질 수 있으니, 화면의 **JSON 내보내기**로 주기적으로 백업하세요. **JSON 가져오기**로 복원할 수 있습니다.

## 파일

| 파일 | 설명 |
| --- | --- |
| `index.html` | 앱 전체 (HTML + CSS + JavaScript 한 파일) |
| `manifest.webmanifest` | 홈 화면 앱 이름·색·시작 주소·아이콘 정보 |
| `icon-192.png`, `icon-512.png`, `icon.svg`, `apple-touch-icon.png` | 앱 아이콘 |
