# alex-roh.github.io
Public personal blog (Astro site in `astro-site/`, theme history in `README.md`) on GitHub Pages at https://alex-roh.github.io/.

## Read by task
| Task | Read | Check |
|---|---|---|
| Write or change a post | the `AGENTS.md` under that post folder, if one exists | none |
| Change the site code | `astro-site/` | `npm test` in `astro-site/` |

## Repo-only rules
- This repo is public: keep private content, credentials and personal information out of content and build output.

## Deploy
- GitHub Pages deploys through the workflow `.github/workflows/deploy-astro.yml`, which runs when a push to main changes `astro-site/`.
- GitHub Actions is currently off for this repo. After pushing, check whether Pages updated.
