# GOE416 CMS Portfolio Site

4.16 민주시민교육원 CMS 프로젝트를 개발자 포트폴리오로 소개하기 위한 정적 HTML 사이트입니다.

## 구성

- `index.html`: 포트폴리오 메인 페이지
- `assets/css/style.css`: 반응형 레이아웃과 비주얼 스타일
- `assets/js/main.js`: 모바일 내비게이션과 헤더 스크롤 상태 처리

## 실행

브라우저에서 `index.html`을 직접 열거나 정적 서버로 실행합니다.

```bash
python -m http.server 8080
```

위 명령을 `portfolio-site` 폴더에서 실행한 뒤 `http://localhost:8080`으로 접속하면 됩니다.

## 배포 전 수정 권장

- `index.html`의 Contact 섹션에 있는 이메일, GitHub, LinkedIn 주소
- 본인 역할, 기간, 성과 수치가 있다면 Overview 또는 Engineering Highlights 문구
- 실제 화면 캡처가 있다면 Hero 또는 Feature 섹션에 이미지 추가
