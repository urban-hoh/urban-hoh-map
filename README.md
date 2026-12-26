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

- `theme` 값에 따라 핀 색이 정해집니다: 신도시, TOD·교통, 수변, 스마트시티,
  정비·재생, 역사·문화, 행사·학술, 기타.
- 새 답사 게시물이 생기면 해당 장소의 `records`에 항목을 추가하거나,
  새 장소 객체를 `places`에 추가한 뒤 `data.json`만 다시 배포하면 됩니다.
- 데이터에는 장소, 카테고리, 날짜, 요약, 게시글 링크만 담습니다.
  사진, 게시물 원문, 개인 메모는 포함하지 않습니다.
