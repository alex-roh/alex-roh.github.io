공통 규칙: 세션 시작 훅이 `[공통 규칙]`으로 넣는다. 없거나 `못 받음`이면 첫 답에서 말하고 저장소 옆 `agent-kit/RULES.md`를 읽는다.

# alex-roh.github.io
Public personal blog (Astro site in `astro-site/`, theme history in `README.md`) on GitHub Pages at https://alex-roh.github.io/.

## 일별로 읽을 것
| 일 | 읽을 것 | 검사 |
|---|---|---|
| Write or change a post | the `AGENTS.md` under that post folder, if one exists | none |
| Change the site code | `astro-site/` | `npm test` in `astro-site/` |

## 이 저장소에서만 지킬 것
- This repo is public: never put private content, credentials or personal information into content or build output.

## 배포
- GitHub Pages deploys only through Actions: pushing a commit that changes `astro-site/` to main makes `deploy-astro.yml` deploy.
- If Actions is off, nothing deploys, so after pushing check that Pages updated.
