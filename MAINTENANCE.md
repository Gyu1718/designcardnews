# 유지보수 가이드

## 배포 기준
- 최신 실사용 파일: index.html
- 사진 폴더: assets/backgrounds/
- 패치노트: patch-notes/

## GitHub Pages 업로드 시 필수
- index.html만 올리지 말 것
- assets/backgrounds/ 폴더 전체를 함께 올릴 것
- .nojekyll 유지
- robots.txt 유지

## 사진팩 추가 방법
1. assets/backgrounds/에 jpg 추가
2. index.html의 사진팩 목록 또는 자동 목록 영역에 키 추가
3. 카드/표지 추천 프리셋 필요 시 별도 추가
4. 패치노트 작성

## 보안
- API Key, Token, Secret을 넣지 말 것
- 유료 원고 전문을 기본값으로 넣지 말 것
- 개인정보, 교회 명단, 수험생 명단을 넣지 말 것

## 백업
- 큰 수정 전 ZIP으로 전체 백업
- GitHub에서는 커밋 단위를 작게 나눌 것
