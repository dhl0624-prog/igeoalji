# 이거알지 추천템

영상(쇼츠·클립)과 쓰레드에서 소개한 쿠팡 상품을 한 페이지에서 번호·이름으로 찾아보는 쇼핑 안내 페이지입니다.

- 주소: https://dhl0624-prog.github.io/igeoalji/
- 정적 페이지: `index.html` (HTML/CSS/JS 한 파일, 외부 라이브러리 없음)
- 상품 데이터: `products.json`

## 고지

이 페이지는 쿠팡 파트너스 활동의 일환으로, 이에 따른 일정액의 수수료를 제공받습니다. 상품 가격은 구매자에게 달라지지 않습니다.

카드에 표시된 가격은 해당 상품을 소개할 때 확인한 가격이며, 실제 판매가·할인·배송비·재고는 쿠팡에서 달라질 수 있습니다.

## 상품 추가·수정

`products.json`의 `products` 배열에 항목을 추가합니다.

```json
{
  "no": 36,
  "name": "상품명",
  "detail": "옵션·구성 (선택)",
  "price": 12900,
  "listPrice": 19900,
  "meta": "짧은 특징 한 줄",
  "cat": "living",
  "checked": "2026-12-12",
  "link": "https://link.coupang.com/a/발급받은단축링크",
  "keywords": ["검색어", "동의어"]
}
```

- `no`: 카드 번호. 검색창에서 `36`, `36번` 모두 매칭됩니다.
- `cat`: `living`(생활·주방) · `food`(식품) · `beauty`(뷰티) · `christmas`(크리스마스) · `fun`(웃긴 선물)
- `price`가 `null`이면 카드에 "가격은 쿠팡에서 확인해 주세요"로 표시됩니다.
- `link`는 쿠팡 파트너스에서 실제 발급한 단축 링크만 넣습니다.

## 배포 방법

GitHub Pages가 **`gh-pages` 브랜치**를 소스로 설정되어 있습니다(저장소 Settings → Pages).

따라서 수정할 때는 `main`과 `gh-pages` 두 브랜치를 함께 갱신해야 사이트에 반영됩니다.

```
git add -A
git commit -m "상품 추가"
git push origin main
git push origin main:gh-pages
```

원하시면 Settings → Pages에서 Source 브랜치를 `main` / `/ (root)`로 바꿔 `main` 한 곳만 관리해도 됩니다.
