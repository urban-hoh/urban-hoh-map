# urban_hoh map

도시·공간 답사 기록을 지도에서 살펴보는 정적 웹사이트입니다.
GitHub Pages 같은 정적 호스팅에 이 폴더를 그대로 올리면 됩니다.

## 구조

- `index.html` — 단일 페이지 사이트. Leaflet + OpenStreetMap 타일로 지도를 그리고,
  주제 레이어 토글, 검색, 지역/연도 필터, 장소 목록, 상세 카드, 지도 밖 기록을 제공합니다.
  방문자 보기 전용이며 수정 UI는 없습니다.
- `data.json` — 답사지와 기록 데이터. 페이지가 실행 시점에
  `data.json?v=<타임스탬프>` 로 캐시 없이 불러오므로, 이 파일만 교체하면
  같은 URL에서 자동으로 최신 내용이 보입니다.
- `thumbs.json` — 게시물 썸네일 모음. 배포 경로(GitHub push)가 UTF-8 텍스트
  파일만 받으므로 JPEG를 개별 파일로 올리지 않고, shortcode →
  `data:image/jpeg;base64,...` 매핑을 담은 단일 텍스트 파일로 배포합니다.
  페이지는 이를 캐시 없이 비동기로 불러오며, 도착 전에는 플레이스홀더
  카드로 먼저 렌더링한 뒤 사진으로 교체합니다. 로컬 `thumbs/` 폴더는
  원본 보관용일 뿐 배포 대상이 아닙니다.

## 데이터 형식

```json
{
  "title": "urban_hoh map",
  "places": [
    {
      "id": 1,
      "name": "장소 이름",
      "locality": "동네/행정구역",
      "region": "수도권",
      "theme": "신도시",
      "lat": 37.39,
      "lng": 127.11,
      "records": [
        {"date": "2025-01-12", "category": "신도시", "summary": "요약", "url": "https://www.instagram.com/p/.../"}
      ]
    }
  ],
  "unmapped": [
    {"date": "2025-01-01", "category": "기타", "summary": "요약", "url": "https://www.instagram.com/p/.../"}
  ]
}
```

- `theme` 값에 따라 핀 색이 정해집니다: 신도시, 교통•역세권 개발, 수변도시, 스마트시티•Urban AI,
  도시정비•재생, 도시역사•문화, 학술활동•컨퍼런스, 기타.
- 새 답사 게시물이 생기면 해당 장소의 `records`에 항목을 추가하거나,
  새 장소 객체를 `places`에 추가한 뒤 `data.json`만 다시 배포하면 됩니다.
- 데이터에는 장소, 카테고리, 날짜, 요약, 게시글 링크만 담습니다.
  게시물 원문과 개인 메모는 포함하지 않으며, 사진은 썸네일만
  `thumbs.json`에 담습니다.

## 디자인 (2026-12-27 집코노미맵 스타일)
- 전체 화면 OpenStreetMap + 상단 파란 바(로고·검색), 카테고리 칩(개수 표시, 토글), 지역/연도 선택 칩.
- 마커: 줌 9 미만은 테마 색 점, 줌 9 이상은 게시물 썸네일 사진 카드(테마 색 테두리, 장소명 라벨, 복수 기록 시 +N 배지).
- 카드 클릭 시 하단 시트(데스크톱은 우하단 패널)에 기록 목록(썸네일·날짜·카테고리·요약·게시글 보기).
- 하단 "지도 밖 기록 N" 바를 누르면 미매핑 기록 목록.
- 썸네일은 최대 480px·80KB 이하 JPEG를 base64 data URI로 변환해 `thumbs.json`에 shortcode 키로 저장한다. data.json 각 record의 `image` 필드(`thumbs/<shortcode>.jpg`) 또는 게시글 URL에서 shortcode를 뽑아 조회하므로, `image` 필드는 경로가 아니라 키 참조로만 쓰인다.
- 주 1회 업데이트 시 새 게시물을 data.json에 추가할 때, 그 썸네일도 받아 `thumbs.json`에 새 shortcode 항목으로 함께 추가해 같이 배포할 것. thumbs.json에 없는 기록은 색상 플레이스홀더 카드로 표시됨.
