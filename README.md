# 사단법인 공간 홈페이지

https://gonggan.org

## 글 올리기 (관리자)

1. https://gonggan.org/admin/ 에 들어가 **GitHub로 로그인**합니다.
2. 왼쪽 메뉴에서 공지사항, 회원소식 등을 골라 **새로 만들기**를 누릅니다.
3. 제목·날짜·본문을 쓰고 **저장(게시)** 을 누르면 1~2분 뒤 홈페이지에 나타납니다.

인사말, 임원 명단, 연락처, 협력기관은 **기본 정보·고정 내용**에서 고칩니다.

## 구조

| 폴더 | 내용 |
|---|---|
| `src/news/notice`, `src/news/member` | 공지사항, 회원소식 |
| `src/research` | 연구·정책 자료 (PDF) |
| `src/programs`, `src/projects` | 교육 공고, 현장지원·위탁 사업 |
| `src/events` | 포럼·세미나 |
| `src/_data` | 기본 정보, 인사말, 임원, 협력기관, 주요사업 6개 |
| `src/uploads` | 관리자 페이지에서 올린 사진·파일 |
| `src/admin` | 관리자 페이지 (Decap CMS) 설정 |
| `src/assets/style.css` | 디자인. 대표 색은 맨 위 `--accent` 한 줄 |

## 개발자용

```bash
npm install
npm start      # http://localhost:8080 미리보기
npm run build  # _site 폴더에 결과물
```

배포: Cloudflare Workers (GitHub main 에 올리면 자동 배포, 설정은 `wrangler.jsonc`).
- 정적 파일: `npm run build` → `_site`
- 문의하기 양식: `worker/index.js` 가 `/api/contact` 를 받아 Cloudflare Email Routing 으로 메일 전송
  - 받는 주소: Cloudflare 대시보드 > gonggan-homepage > Settings > Variables 의 `CONTACT_TO` (쉼표로 여러 개)
  - 받는 주소는 Email Routing > Destination addresses 에서 인증되어 있어야 합니다.
  - 스팸 방지: 숨은 칸(봇만 채움), 화면을 연 뒤 5초 안 전송 차단, Cloudflare Turnstile(사람인지 확인)
    - Turnstile 은 대시보드 변수 `TURNSTILE_SITE_KEY`(Text), `TURNSTILE_SECRET`(Secret) 두 개를 넣으면 켜집니다. 비어 있으면 확인 칸 없이 동작합니다.
