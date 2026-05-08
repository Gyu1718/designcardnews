# GitHub 배포 전 체크리스트

## 업로드 전

- [ ] `index.html`이 최신 버전인지 확인
- [ ] `README.md` 포함 여부 확인
- [ ] `robots.txt` 포함 여부 확인
- [ ] `.nojekyll` 포함 여부 확인
- [ ] `patch-notes/` 포함 여부 확인
- [ ] `versions/` 포함 여부 확인

## 보안 확인

- [ ] API Key 없음
- [ ] Secret Key 없음
- [ ] Access Token 없음
- [ ] OAuth Client Secret 없음
- [ ] 유료글 전문 없음
- [ ] 출간 전 원고 전문 없음
- [ ] 개인정보 없음
- [ ] 교회 명단 / 수험생 명단 없음

## GitHub Pages 설정

1. 저장소 생성
2. 파일 업로드
3. Settings → Pages 이동
4. Branch: `main`
5. Folder: `/root`
6. Save
7. 배포 주소 확인

## 배포 후 테스트

- [ ] 페이지가 열리는지 확인
- [ ] 카드뉴스 미리보기 작동 확인
- [ ] 책표지 미리보기 작동 확인
- [ ] 사진팩 선택 확인
- [ ] PNG 저장 확인
- [ ] JSON 내보내기 확인
- [ ] JSON 불러오기 확인
- [ ] 세션 저장/복원 확인
