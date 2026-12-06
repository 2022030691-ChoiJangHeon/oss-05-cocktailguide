# oss-05-cocktailguide

##todo##
1. large frame
2. UI template
3. UX flowchart
4. repository

## 천우영 AI 사용 내역 (AI Usage)

본 프로젝트의 style.css파일 제작, 서브페이지 구축 및 태그 검색 기능 구현 과정에서 아래와 같이 생성형 AI를 활용했습니다.

* **사용 도구:** Gemini 
* **활용 영역 및 세부 내역**
  1. **칵테일 서브페이지 20종 HTML 생성 (`pages/*.html`)**
     * `template.html` 구조와 팀 파일 명명 규칙(첫 줄 메뉴명 주석, 메뉴명 앞 3글자 파일명, `파일-요소.(확장자)` asset 주석)을 기준으로 20개 서브메뉴 페이지 초안 생성
     * `메뉴 - 태그.pdf` 기준으로 각 페이지의 `<meta name="tags">` 메타데이터 및 본문 태그 목록 일괄 반영
  2. **초기화면 태그 필터링 구현 (`initial.html`)**
     * 서브페이지 메타데이터 기반 검색 스크립트 및 순수 HTML/CSS(`:checked` 선택자) 기반 태그 필터링 구조 설계 참고
  3. **스타일시트 색상 통일 (`css/style.css`)**
     * `ini.css`의 컬러 팔레트를 참고하여 서브페이지 `:root` 색상 변수 매핑

* **직접 검수 및 수정 사항**
  * 메뉴 앞 3글자 규칙 적용 시 파일명이 중복되는 항목(`Whiskey Sour` → `whi.html`, `White Russian` → `whir.html`) 분리 및 경로 정비
  * 루트 폴더 구조(`initial.html`, `pages/`, `css/`)에 맞춰 상대 경로(`../initial.html`, `../css/style.css`) 검수
  * VSCode Live Server 및 GitHub 브랜치 병합 환경에서 페이지 이동·태그 필터링 동작 직접 테스트