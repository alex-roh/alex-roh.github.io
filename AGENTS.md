Common rules: the session start hook injects them as `[공통 규칙]`. If missing or `못 받음`, say so in your first reply, then read `RULES.md` in the `agent-kit` folder next to this repo.

# alex-roh.github.io
Public personal blog (Astro site in `astro-site/`, theme history in `README.md`) on GitHub Pages at https://alex-roh.github.io/.

## Read by task
| Task | Read | Check |
|---|---|---|
| Write or change a post | the `AGENTS.md` under that post folder, if one exists | none |
| Change the site code | `astro-site/` | `npm test` in `astro-site/` |

## Repo-only rules
- This repo is public: never put private content, credentials or personal information into content or build output.

## Deploy
- GitHub Pages deploys only through Actions: pushing a commit that changes `astro-site/` to main makes `deploy-astro.yml` deploy.
- If Actions is off, nothing deploys, so after pushing check that Pages updated.
