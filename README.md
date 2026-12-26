# Drive File Uploader — public pages

Home page and privacy policy of the Google OAuth app **Drive File Uploader**. The app's Google sign-in (consent)
screen links to these pages.

- Home page: https://to-be-billionaire.github.io/outback-pub/
- Privacy policy: https://to-be-billionaire.github.io/outback-pub/privacy.html

## Files

| File | What it is |
|---|---|
| `index.html` | Home page: what the app does and which Google permission it uses |
| `privacy.html` | Privacy policy: what the app accesses and stores, sharing, removing access, contact |
| `.nojekyll` | Serve the files as they are (no Jekyll build) |

## Branches

- `staging` and `product`. The default branch is `product`, and GitHub Pages serves it (root folder).
- To change a page: work branch → PR to `staging` → PR from `staging` to `product`.

## Rules

- This repository is **public**. Never put secrets, tokens, internal names or infrastructure details here.
- Keep the pages factual. If the app's permission or data handling changes, update `privacy.html` in the same change.

---

## 한국어

구글 OAuth 앱 **Drive File Uploader**의 홈페이지와 개인정보처리방침입니다. 앱의 구글 로그인(동의) 화면이 이 페이지를 링크합니다.

- 홈페이지: https://to-be-billionaire.github.io/outback-pub/
- 개인정보처리방침: https://to-be-billionaire.github.io/outback-pub/privacy.html

브랜치는 `staging`·`product`이고 기본 브랜치는 `product`이며 GitHub Pages가 이 브랜치를 보여 줍니다. 페이지를 바꿀 때는
작업 브랜치 → `staging` PR → `staging`에서 `product`로 PR 순서입니다.

**공개 레포입니다.** 비밀값·토큰·내부 이름·인프라 정보는 절대 넣지 않습니다.
