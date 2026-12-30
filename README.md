# 오늘의 픽템 — 전체 링크 모음

유튜브 쇼츠 채널 [오늘의 픽템(@todays_picktem)](https://www.youtube.com/@todays_picktem)에서 소개한 상품의 쿠팡 파트너스 링크와 쇼츠 영상을 한 페이지에 모아 둔 링크 모음입니다.

- 페이지: https://codeforce1159-svg.github.io/picktem-links/
- 데이터: `products.json` (1번~21번 상품)
- 화면: `index.html` (단일 파일, 외부 빌드 도구 없음 — GitHub Pages가 `main` 브랜치에서 자동 배포)

## 새 상품 추가 방법 (매일 쇼츠 업로드 후)

1. `products.json` 맨 끝에 새 상품 객체를 추가합니다 (`id`는 다음 번호, `title`, `price`, `spec`, `tag`, `coupangUrl`, `shortsUrl`, `label`, `date`, `rocket`).
2. 커밋하고 `main`에 push합니다: `git add products.json && git commit -m "상품 14번 추가" && git push`
3. 1~2분 뒤 https://codeforce1159-svg.github.io/picktem-links/ 에서 반영을 확인합니다. (Sync updates 같은 별도 작업 불필요 — 자동 배포)

## 로컬 미리보기

`index.html`은 `products.json`을 `fetch`로 불러오므로 파일을 더블클릭(`file://`)하면 목록이 비어 보입니다. 폴더에서 아래처럼 간단한 서버를 띄워 확인하세요.

```bash
python3 -m http.server 8000
# 브라우저에서 http://localhost:8000 열기
```

## 상품 객체 예시

```json
{
  "id": 14,
  "title": "상품명",
  "price": "1만 원대",
  "spec": "핵심 스펙 한 줄",
  "tag": "카테고리",
  "coupangUrl": "https://link.coupang.com/a/...",
  "shortsUrl": "https://youtube.com/shorts/...",
  "label": "프로필 링크 라벨",
  "date": "2026-12-26",
  "rocket": true
}
```

> 이 페이지는 쿠팡 파트너스 활동의 일환으로, 이에 따른 일정액의 수수료를 제공받습니다.
