# STRUCTURE · lauren-interior-sample (v0.1 · 원페이지 · Hotel Daily)

```
lauren-interior-sample/
├─ index.html                 단일 파일(CSS · JS 인라인) · lang="ko"
├─ wrangler.toml              name = lauren-interior-sample → lauren-interior-sample.lgt3232.workers.dev
├─ .assetsignore              img/ · _old/ · 문서 · wrangler 배포 제외 (레포에 꼭 있어야 함 · R-86)
├─ lr-bellefair-v01.woff2     영문 제목 · 워드마크(Bellefair 400 · 라틴만 · 숫자 라이닝)
├─ lr-pretendard-v01.woff2    본문 · 한글(Pretendard 300–700 · 페이지 글자 서브셋)
├─ lr-hero.webp · lr-hero-m.webp   히어로(1800×1125 / 모바일 900×1125 · <picture>)
├─ lr-liv1–4 · kit1–6 · bath1–6 · entry1–6 · room1–4.webp   공간별 시공 사진(3:4 · 폭 ≤800)
├─ lr-material.webp · lr-shop.webp   자재 보드 · 매장 간판
├─ og-lr-v01.jpg · favicon-v01.png
├─ img/                       인스타 원본 113장(다른 업체 로고 · 사람 포함 · 레포에 올리지 말 것) + _원문.md
└─ CHANGELOG.md / STRUCTURE.md (레포에 안 올림 · R-38 · R-86)
```

## 섹션 순서
헤더 → `.hero`(풀블리드 · 아래 그라데이션 · 흰 글자) → `.facts` 띠 4칸 → 01 `#space`(탭 5 · `.gal` 3열 / 4장 묶음은 `.g4` 4열) → 02 `#philosophy`(사진 + 소개 + `.trust`) → 03 `#project`(`.notes` 4칸 · gap-선 그리드 4장 = 2열 배수 · R-93 해당 없음) → 04 `#portfolio`(`.sizes` 5칸 · `.recent` 5) → 05 `#studios`(본점 카드 / 2호점 카드 + `.shop` · 지도) → 마무리 → 푸터 + `.quick`(900 미만).

## 탭
- `role=tablist/tab/tabpanel` · 좌우 화살표 · Home/End · JS 없으면 탭 숨기고 다섯 묶음 + 묶음 제목(h3) 모두 보임 · 인쇄도 전부.

## 규칙
- 색: 종이 #F6F4F0 · 스톤 #ECE8E1 · 흰 #FFFFFF · 잉크 #2A2622 · 본문 #4A443D · 보조 #6B655D · 금색 #A88B55(선) · 금색 글자 #7A6236 · 선 #DDD7CD. 모서리 2px.
- 제목 Bellefair 400(굵기 지정 · R-58) · 라벨 · 번호는 Pretendard.
- 시간 범위 `.nw`(R-74) · 앵커 이동 JS(R-25) · 리빌 안전망 1.6s.

## 링크
- 전화 본점 031-377-3733 · 2호점 031-212-9979 · 네이버 지도 본점 place 1255759973 · 2호점 지도 검색 · 블로그 lauren_int · 포트폴리오 글 m.blog.naver.com/lauren_int/223658671395 · 인스타 @lauren_interior
