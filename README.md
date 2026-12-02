# 써니 데일리 ☀️

써니님의 홈화면 앱. 매일 아침 6시에 아래 세 가지가 새로 채워집니다.

1. 🌤️ 양산 날씨 · 미세먼지 · 옷차림 한 줄
2. 📰 정치 · 사회 주요 뉴스 4~5건 요약
3. 🗓️ 다가오는 일정 · D-day · 엔화 환율

- 주소: https://aiagent1117-svg.github.io/sunny-daily/
- iPhone: Safari로 열고 **공유 → 홈 화면에 추가** 하면 앱처럼 열립니다.

## 데이터 갱신 방법

`data/daily.json` 한 파일만 고치고 `main`에 푸시하면 화면이 바뀝니다. (화면은 `?t=` 캐시 방지 쿼리로 불러옵니다.)

### 실시간 날씨

날씨 카드의 **현재 기온·체감·날씨 상태·오늘 최고/최저·강수 확률·습도**는 화면을 열거나 새로고침할 때마다 브라우저가 [Open-Meteo](https://open-meteo.com/) API(양산 35.3350, 129.0372)를 `cache: "no-store"`로 직접 호출해 채웁니다. 무료·API 키 없음·CORS 허용.

- 요청이 실패하면 `daily.json`의 `weather.now` / `weather.today` 값으로 조용히 대체됩니다(이때는 상단에 "실시간" 표시가 붙지 않고 아침 관측 시각이 그대로 보입니다).
- `daily.json`은 그대로 아침 6시 브리핑용입니다: 뉴스·환율·D-day·미세먼지·옷차림 한 줄·날씨 fallback.
- 실시간일 때는 하단 출처가 Open-Meteo로 바뀝니다(CC BY 4.0 표시 의무).

| 키 | 내용 |
| --- | --- |
| `updated_at` | ISO 8601 시각. 화면 상단 "마지막 업데이트"에 표시 |
| `weather` | `now`(현재), `today`, `tomorrow`, `air`(미세먼지), `outfit`(옷차림 한 줄) |
| `news.items[]` | `tag`(정치/사회/외교/경제), `title`, `summary`, `source`, `url` |
| `news.life_note` | 생활 밀착 한 줄(선택) |
| `schedule.trip` | `dday`, `title`, `dates`, `flights`, `stays` |
| `schedule.todos[]` | `emoji`, `title`, `detail`, `when` |
| `schedule.exchange` | `value`(100엔 기준 원), `change`, `change_pct`, `direction`, `basis`, `note` |

### 지켜야 할 것

- 날씨는 `weather` 스킬(Apple Weather) 결과를 쓰고, `weather.attribution` / `weather.air_attribution`은 **지우거나 바꾸지 않습니다** (표시 의무). 화면이 실시간 Open-Meteo 값을 받아오면 날씨 출처만 Open-Meteo로 표시되고, 대기질 출처는 그대로 남습니다.
- 개인정보 금지: 전화번호, 집 주소, 계정·키, 예약 번호 등은 넣지 않습니다.
- 뉴스는 확인한 기사 URL만 넣고, 확인되지 않은 내용은 쓰지 않습니다.
- 환율은 한국수출입은행 매매기준율(100엔 기준)을 쓰고 기준일을 함께 적습니다.

## 구성

- `index.html` — 화면(라이트/다크, 새로고침, 카드 렌더링)
- `data/daily.json` — 매일 바뀌는 내용
- `apple-touch-icon.png` / `icon-192.png` / `icon-512.png` — 홈화면 아이콘
- `images/hero-daily.jpg` — 상단 배너, `images/avatar-96.png` — 상단 캐릭터
