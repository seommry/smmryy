# RE:CORD — 최신 프로젝트

## 실행 및 GitHub Pages
1. ZIP 압축을 푼다.
2. RECORD 폴더 **안의 파일과 assets 폴더**를 새 저장소 최상위에 업로드한다. ZIP 자체는 업로드하지 않는다.
3. Settings → Pages → Deploy from a branch → main → / (root) → Save.
4. 배포 완료 후 https://seommry.github.io/저장소이름/ 접속.

로컬에서는 index.html을 브라우저로 열면 된다. index.html은 최신 원본 그대로이며 CSS를 내부에 포함한다. style.css는 동일 스타일의 추출본으로, 수정 시 내부 스타일과 동기화해야 한다. 외부 Galmuri 웹폰트는 네트워크에 의존한다.

## 파일
- index.html: 최신 연동 UI 및 뒤로가기 수정본
- style.css: 최신 내장 CSS 추출본
- PRD.md, design.md, structure.md, reference.md, RECORD-handover.md: 최신 기준을 상단에 추가하고 이전 기록 보존
- interaction.md: 최신 코드 기준 신규 명세
- wireframe.html: 기존 Low-fi 원본 (확장 화면 미반영)
- assets/playlist-import-concept-02.png: 확정 시안 참고 이미지 (실제 구현과 차이 있음)

실제 API 미연동, 브랜드 참고 SVG 사용, BUG-001 미수정, 브라우저 QA 미완료.
