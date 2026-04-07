# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

VinFast (VFS) 기업 분석 대시보드 — 단일 `index.html` 파일로 구성된 정적 웹 애플리케이션. 빌드 도구, 패키지 매니저, 서버가 없으며 브라우저에서 파일을 직접 열어 사용한다.

## Running the Project

빌드/컴파일 단계 없음. 브라우저에서 `index.html`을 직접 열면 된다.

```bash
# Windows
start index.html

# 또는 VS Code Live Server 확장을 사용하면 파일 변경 시 자동 새로고침
```

외부 API(Yahoo Finance, NewsAPI)는 CORS 우회를 위해 `https://api.allorigins.win/get?url=` 프록시를 통해 호출하므로, 인터넷 연결이 필요하다.

## Architecture

모든 코드(HTML, CSS, JavaScript)가 `index.html` 한 파일에 인라인으로 작성되어 있다. 새 파일을 만들지 않고 이 파일만 수정한다.

### CDN 라이브러리 (버전 고정)

| 라이브러리 | 버전 | 용도 |
|---|---|---|
| Tailwind CSS | CDN | 스타일링 (커스텀 vinfast 색상 팔레트) |
| Alpine.js | 3.14.1 | 리액티브 상태 관리 (`x-data="app()"`) |
| Chart.js | 4.4.0 | 재무·인도·지역 차트 |
| lightweight-charts | 4.1.3 | 캔들스틱 주가 차트 |
| Leaflet.js | 1.9.4 | 세계 공장 지도 |
| Font Awesome | 6.5.0 | 아이콘 |

### 상태 관리 (`function app()` — line ~846)

Alpine.js `app()` 함수가 전체 상태를 반환한다. 주요 상태:

- `darkMode` — localStorage(`vf-dark`) 및 OS 설정 기반, `init()`에서 watch
- `candlePeriod` / `candleDataCache` — 캔들 기간 선택 및 TTL 캐시 (장중 1분, 장 마감 1시간)
- `deliveryYear` / `modelSubTab` — 인도 대수 상세 탭 상태 (`'ev'`|`'moto'`)
- `charts{}` — Chart.js 인스턴스 레퍼런스 저장 (차트 재생성 전 `destroy()` 필요)
- `leafletMap` / `leafletMarkers` — Leaflet 지도 인스턴스

### 초기화 흐름 (`init()` — line ~1064)

```
init()
 └─ $nextTick()
     ├─ initCharts()        → Chart.js 차트 전체 생성
     │    └─ initBreakdownCharts()  → 인도 상세 차트 (모델/지역/공장/분기)
     ├─ initMap()           → Leaflet 지도 + 마커
     ├─ initFadeIn()        → IntersectionObserver 스크롤 애니메이션
     ├─ initCandleChart()   → TradingView 캔들 차트 + 30초 스트리밍 타이머
     ├─ fetchNews()         → NewsAPI → allorigins 프록시 → RSS2JSON → 정적 폴백
     └─ fetchStockPrice()   → Yahoo Finance → allorigins 프록시
```

### 차트 업데이트 패턴

- 다크모드 전환 시: `updateChartColors()` → 모든 `this.charts{}` 인스턴스 색상만 업데이트
- 연도 탭/모델 탭 전환 시: `updateBreakdownCharts()` → `initBreakdownCharts()` 재호출 (destroy → recreate)
- 캔들 기간 탭 전환 시: `fetchCandleData(period)` (캐시 히트 시 재사용, 미스 시 Yahoo Finance 재요청)

### VinFast 색상 팔레트 (Tailwind 커스텀)

```
vinfast-navy:   #003087
vinfast-blue:   #0057B8
vinfast-cyan:   #00AEEF
vinfast-red:    #E31837
vinfast-gold:   #F5A623
vinfast-dark:   #1A1D2E  (다크모드 배경)
vinfast-surface:#252842  (다크모드 카드)
```

### 실시간 데이터 흐름

- **캔들 차트**: Yahoo Finance `v8/finance/chart/VFS` → allorigins 프록시 → OHLCV 파싱
- **스트리밍**: `isMarketOpenNow()` (DST 인식 ET 기준 09:30~16:00, 주말 제외) 가 true일 때만 30초마다 `streamLatestTick()` 실행
- **뉴스**: NewsAPI → allorigins 프록시 → 실패 시 RSS2JSON(Reuters/Yahoo RSS) → 실패 시 정적 6개 기사

### 섹션별 HTML 구조

각 `<section>` 말미에 `<!-- 참조 -->` 블록이 있다. 섹션 순서:
`#about` → `#financials` → `#factories` → `#products` → `#news` → `#insights` → `<footer>`

### 데이터 수정 시 주의사항

- **인도 대수 데이터**: `deliveries[]` 배열과 `deliveryBreakdown{}` 객체를 모두 수정해야 한다. `deliveryTotal(yr)`은 `modelEV.data + modelMoto.data` 합산이며, 연도별 총합이 `deliveries[].count`와 일치해야 한다.
- **Chart.js 차트 추가 시**: `this.charts.myChart`에 인스턴스를 저장하고, `updateChartColors()`에서 다크모드 대응을 추가해야 한다.
- **캔들 차트**: lightweight-charts API는 Chart.js와 다르다. 시리즈는 `this.candleSeries`에 저장되며 `update()`로 틱을 추가한다.
