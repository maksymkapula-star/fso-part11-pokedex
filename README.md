# Full Stack Open – Pokedex CI/CD

Part 11 exercises: a CI/CD pipeline for the Pokedex app.

- Deployed app: <ADD YOUR RENDER URL HERE>
- Own pipeline (exercises 11.21–11.22): https://github.com/maksymkapula-star/fso-part13-blogs

## Scripts

| Command | What it does |
|---|---|
| `npm start` | webpack dev server |
| `npm run build` | production bundle into `dist/` |
| `npm run start-prod` | serves `dist/` with Express (port `PORT`, default 5000) |
| `npm run eslint` | lint |
| `npm test` | Jest unit tests |
| `npm run test:e2e` | Playwright end-to-end tests (starts the server itself) |

## Pipeline

`.github/workflows/pipeline.yml` runs lint and unit tests in parallel, then the production build and the
Playwright tests. On a push to `main` it triggers the Render deploy hook, tags the release with a patch bump and
sends a Discord notification. Pull requests run only the checks. A commit message containing `#skip` prevents
the deployment and the tag.

`.github/workflows/health-check.yml` pings `/health` of the deployed app once a day (and on manual dispatch).

### Required repository settings

- Secret `RENDER_DEPLOY_HOOK`: the deploy hook URL from the Render dashboard
- Secret `DISCORD_WEBHOOK`: the course Discord webhook
- Variable `DEPLOY_URL`: e.g. `https://full-stack-open-pokedex.onrender.com`
- Settings → Actions → General → Workflow permissions: *Read and write*
- Branch protection for `main`: require the status checks to pass before merging
