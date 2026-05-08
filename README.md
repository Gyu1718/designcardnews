# Giu Design Studio

Giu Design Studio는 카드뉴스, 책표지, 블로그 대표이미지, Substack 썸네일/헤더 이미지를 제작하기 위한 정적 HTML 기반 디자인 도구입니다.

## 사용 방법

1. GitHub 저장소에 이 폴더의 파일을 업로드합니다.
2. GitHub Pages를 활성화합니다.
3. 배포된 주소에서 `index.html`을 엽니다.
4. 데스크탑 브라우저에서 작업합니다.

## 권장 환경

- Chrome 또는 Edge 최신 버전
- 데스크탑 / 노트북 권장
- 모바일 편집 비권장

## 저장 방식

이 앱은 서버 저장소를 사용하지 않습니다.

- 프리셋: 브라우저 `localStorage` 저장
- 세션: 브라우저 `localStorage` 저장
- 백업: JSON 내보내기/불러오기 사용
- 이미지 출력: 브라우저에서 PNG 생성

다른 기기에서 같은 작업을 이어가려면 JSON 내보내기 후 다른 기기에서 불러오면 됩니다.

## 공개 저장소 사용 시 주의

GitHub Pages에 올리면 앱 코드와 내장 배경 이미지는 공개됩니다.

다음 자료는 HTML 안에 직접 넣지 마세요.

- 유료글 전문
- 출간 전 원고 전문
- 개인정보
- 교회 명단 / 수험생 명단
- API Key
- Secret Key
- Access Token
- OAuth Client Secret

## 색인 방지

`index.html`에는 `noindex, nofollow` 메타 태그가 들어 있습니다.
또한 `robots.txt`에서 전체 크롤링을 막도록 설정했습니다.

다만 이것은 검색엔진에 대한 요청일 뿐, 완전한 보안 장치가 아닙니다.
정말 비공개 자료는 공개 저장소에 올리지 마세요.

## 파일 구조

```txt
.
├─ index.html
├─ README.md
├─ robots.txt
├─ .nojekyll
├─ patch-notes/
│  └─ 2.3.md
└─ versions/
   └─ giu_design_studio_2_3_photo_pack_expansion.html
```

## 업데이트 방식

새 버전이 나오면:

1. 기존 `index.html`을 새 HTML로 교체합니다.
2. 이전 버전은 `versions/`에 보관합니다.
3. 패치노트는 `patch-notes/`에 추가합니다.
4. Commit 후 GitHub Pages 반영을 기다립니다.

## 현재 버전

- Giu Design Studio 2.3 Photo Pack Expansion
