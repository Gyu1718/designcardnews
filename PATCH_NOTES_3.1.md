# Giu Design Studio 3.1 PNG Save Patch

## 수정 내용
- html2canvas가 파싱하지 못하는 CSS `color-mix()` 문법을 모두 제거했습니다.
- PNG 저장 중 발생하던 오류 `Attempting to parse an unsupported color function "color"` 대응 패치입니다.
- `rgba(...)`, `#hex`, `transparent` 기반 CSS로 치환했습니다.

## 확인 사항
- index.html 안의 `color-mix(` 잔여 개수: 0
- index.html 안의 `color(` 잔여 개수: 0

## 배포 방법
1. 기존 저장소의 `index.html`을 이 패치본의 `index.html`로 교체합니다.
2. 기존 `assets/backgrounds/` 폴더는 그대로 유지합니다.
3. GitHub Pages 배포 후 아래를 테스트합니다.
   - 현재 카드 PNG 저장
   - 전체 카드 ZIP 저장
   - 표지 PNG 저장
