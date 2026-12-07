---
name: deploy-agent
description: Multi-step deployment agent for full-stack apps. Build → Test → GitHub → Cloudflare Workers (and Pages) with human approval at each step.
metadata:
  clawdbot:
    emoji: "🚀"
    requires:
      bins: ["gh", "cf", "git"]
---

# deploy-agent

Deploy full-stack applications via a multi-step workflow with human approval at each stage.

## Quick Start

```bash
# Install via ClawdHub
clawdhub install deploy-agent

# Initialize a new deployment
deploy-agent init my-app

# Check status
deploy-agent status my-app

# Continue through steps
deploy-agent continue my-app
```

## Workflow Steps

| Step | Command | Description | Requires Approval |
|------|---------|-------------|-------------------|
| 1 | `deploy-agent init <name>` | Start deployment | ✅ Design phase |
| 2 | `deploy-agent build <name>` | Build app | ✅ Before testing |
| 3 | `deploy-agent test <name>` | Test locally | ✅ Before GitHub |
| 4 | `deploy-agent push <name>` | Push to GitHub | ✅ Before Cloudflare |
| 5 | `deploy-agent deploy <name>` | Deploy to Cloudflare Workers | ✅ Final |

## Commands

### Initialize Deployment
```bash
deploy-agent init my-app
```
Creates a new deployment state and waits for design input.

### Check Status
```bash
deploy-agent status my-app
```
Shows current step, approvals, and deployment info.

### Continue
```bash
deploy-agent continue my-app
```
Get guidance on what to do next in the current step.

### Build (Step 2)
```bash
deploy-agent build my-app
```
After designing with C.R.A.B, run this to build the app.

### Test (Step 3)
```bash
deploy-agent test my-app
```
Verify the app is running locally (`cf dev` or framework dev server) before pushing.

### Push to GitHub (Step 4)
```bash
deploy-agent push my-app [repo-name]
```
Creates GitHub repo and pushes code. Default repo name = app name.

### Deploy to Cloudflare (Step 5)
```bash
deploy-agent deploy my-app [custom-domain]
```
Deploys to **Cloudflare Workers** using the [`cf` CLI](https://developers.cloudflare.com/cf/). Default domain: `{name}.sheraj.org`.

- **Auto-configure & deploy (Vite, SPAs, full-stack Workers):** Run `cf init .` to detect the project and generate [`cloudflare.config.ts`](https://developers.cloudflare.com/cf/projects/cloudflare-config/) plus a `deploy` script, test locally with `cf dev`, and deploy with `cf deploy`.
- **Prebuilt static sites:** Build the site first (e.g., `npm run build`), then deploy the output folder directly with `cf deploy ./dist` (or `./out` / `./public`).
- **Git-connected CI/CD:** Connect the GitHub repository with [Cloudflare Workers Builds](https://developers.cloudflare.com/workers/ci-cd/builds/), or deploy from GitHub Actions with `npx cf build` followed by `npx cf deploy --prebuilt --mode production` ([`cf` in CI](https://developers.cloudflare.com/cf/ci/)).
- **Custom domains:** Set `domains: ["my-app.sheraj.org"]` under `worker` in `cloudflare.config.ts` (or add a Custom Domain in the Cloudflare dashboard under **Workers & Pages → Settings → Domains & Routes**).
- **Existing Cloudflare Pages projects:** Use `wrangler pages deploy <output-dir> --project-name=<name>` if deploying to an existing Pages project.

### Cancel
```bash
deploy-agent cancel my-app
```
Aborts and cleans up the deployment.

### List
```bash
deploy-agent list
```
Shows all active deployments.

## Example Session

```bash
# Start new deployment
$ deploy-agent init my-blog
🚀 Deployment initialized: my-blog
Step 1: Design your app with C.R.A.B

# ... design phase with C.R.A.B ...

$ deploy-agent build my-blog
🚀 Build complete! Step 2: Local Testing
Start dev server: cd my-blog && cf dev

# ... test locally ...

$ deploy-agent push my-blog
🚀 GitHub repository ready!
Say 'deploy-agent deploy my-blog' to deploy to Cloudflare

$ deploy-agent deploy my-blog my-blog.sheraj.org
🎉 Deployment complete!
App live at: https://my-blog.sheraj.org
```

## State Management

State stored in: `~/.clawdbot/skills/deploy-agent/state/{deployment-name}.json`

```json
{
  "name": "my-blog",
  "step": 5,
  "status": "deployed",
  "created_at": "2026-01-18T08:00:00Z",
  "repo_url": "https://github.com/user/my-blog",
  "domain": "https://my-blog.sheraj.org"
}
```

## Requirements

| Tool | Purpose |
|------|---------|
| `gh` | GitHub repo creation and management |
| `cf` | Cloudflare Workers deployment (`npm install --global cf`, Node.js 22.18+) |
| `git` | Version control |
| `jq` | JSON parsing (for state management) |
| `wrangler` *(optional)* | Existing Wrangler or Cloudflare Pages projects |

## Configuration

Sign in interactively with the `cf` CLI:
```bash
cf auth login
cf auth whoami
```

For unattended agents or CI, set environment variables (or place them in a gitignored `.env` file):
```bash
export CLOUDFLARE_API_TOKEN="your-cloudflare-token"
export CLOUDFLARE_ACCOUNT_ID="your-account-id"
```

See [Use `cf` with coding agents](https://developers.cloudflare.com/cf/agents/) and [Use `cf` in CI](https://developers.cloudflare.com/cf/ci/) for token permissions and non-interactive behavior.

## Notes

- Each deployment is independent
- State persists across sessions
- Human approval required at each major step
- Use "cancel" to abort anytime

---

## Next.js + Cloudflare D1 Deployment Guide

### Cloudflare Workers (Recommended)

#### Full-Stack / SSR Next.js + D1 with `vinext`

Use [`vinext`](https://vinext.dev/) to run Next.js (14+, including Next.js 15 and 16) with App Router, Route Handlers, SSR, and D1 bindings on Cloudflare Workers ([Next.js on Cloudflare Workers](https://developers.cloudflare.com/workers/framework-guides/web-apps/nextjs/)).

> Run `npx vinext init` directly for Next.js projects rather than `cf init .`.

**1. Check compatibility and initialize `vinext`**
```bash
npx vinext check
npx vinext init
```

In non-interactive agent sessions, pass explicit flags:
```bash
npx vinext init --platform=cloudflare --name my-app --cdn-cache=none --data-cache=none --image-optimization=none
```

`vinext init` adds `vite.config.ts`, `cloudflare.config.ts`, and `dev:vinext`, `build:vinext`, `start:vinext`, and `deploy:vinext` scripts to `package.json`. Ensure `"type": "module"` is set in `package.json`.

**2. Customize D1 bindings and domains in `cloudflare.config.ts` (optional)**
```ts
import { bindings, defineConfig } from "cf/config";

export default defineConfig({
  worker: {
    name: "my-app",
    compatibilityDate: "2026-11-27",
    domains: ["my-app.sheraj.org"],
    env: {
      DB: bindings.d1({ name: "my-db" }),
    },
  },
});
```

Regenerate binding types after adding or updating bindings, and include `.cloudflare/types` in `tsconfig.json`:
```bash
cf workers types
```

**3. Access D1 in Route Handlers or Server Components**

Import `env` directly from `cloudflare:workers` — no `export const runtime = 'edge'` declaration is needed:
```ts
import { env } from "cloudflare:workers";

export async function GET() {
  const { results } = await env.DB.prepare("SELECT * FROM tasks").all();
  return Response.json({ data: results });
}
```

**4. Develop, build, and deploy**
```bash
npm run dev:vinext
npm run build:vinext
npx @vinext/cloudflare deploy
```

#### Static Next.js Export on Workers Static Assets

If your Next.js app uses `output: "export"` in `next.config.*` (no SSR), build it and deploy the static `./out` directory directly to [Workers Static Assets](https://developers.cloudflare.com/workers/static-assets/):
```bash
npm run build
cf deploy ./out
```

#### Pre-Deployment Checklist (Workers)

| Check | Command | Fix if Failed |
|-------|---------|---------------|
| `cf` CLI authenticated | `cf auth whoami` | `cf auth login` or set `CLOUDFLARE_API_TOKEN` |
| Package lock sync | `rm -rf node_modules package-lock.json && npm install` | Commit `package-lock.json` |
| ESM enabled | Check `"type": "module"` in `package.json` | Add `"type": "module"` |
| `vinext` compatibility | `npx vinext check` | Resolve reported items, then run `npx vinext init` |
| Binding types up to date | `cf workers types` | Include `.cloudflare/types` in `tsconfig.json` |

#### Common Issues & Fixes (Workers)

| Issue | Error | Fix |
|-------|-------|-----|
| Lock file mismatch | `npm ci can only install packages when your package.json and package-lock.json are in sync` | `rm -rf node_modules package-lock.json && npm install && git add package-lock.json` |
| Non-interactive `vinext init` | `vinext init needs Cloudflare cache and image choices` | Pass `--platform=cloudflare --name <name> --cdn-cache=none --data-cache=none --image-optimization=none` |
| Multiple Cloudflare accounts | `More than one account available` | Set `CLOUDFLARE_ACCOUNT_ID` or `accountId` in `cloudflare.config.ts` |
| CommonJS config load error | `Cannot use import statement outside a module` | Set `"type": "module"` in `package.json` |
| Missing D1 binding types | TypeScript errors on `env.DB` | Run `cf workers types` and add `".cloudflare/types"` to `tsconfig.json` `include` |

#### CSS Fix (Scrollbar Flicker)
```css
html {
  overflow-x: hidden;
  scrollbar-gutter: stable;
}
body {
  overflow-x: hidden;
}
```

### Cloudflare Pages (Static Export & Existing Projects)

For existing Cloudflare Pages projects or static Next.js exports (`output: "export"`):

| Setting | Value |
|---------|-------|
| Build command | `npm run build` |
| Output directory | `out` |
| Functions | Optional (`functions/` directory for Pages Functions + D1 bindings) |

> For full-stack Next.js SSR + D1, use the **Cloudflare Workers + `vinext`** workflow above instead of `@cloudflare/next-on-pages`.

#### Post-Deployment (Pages Dashboard D1 Binding)

1. Cloudflare Dashboard → Workers & Pages → Select your Pages project → Settings → Bindings (or Functions)
2. Add D1 binding: Variable name `DB` → Select your database

### Reference Documents

- Cloudflare CLI (`cf`): https://developers.cloudflare.com/cf/
- `cloudflare.config.ts` reference: https://developers.cloudflare.com/cf/projects/cloudflare-config/
- Workers Static Assets: https://developers.cloudflare.com/workers/static-assets/
- Workers Builds (Git CI/CD): https://developers.cloudflare.com/workers/ci-cd/builds/
- Next.js on Cloudflare Workers (`vinext`): https://developers.cloudflare.com/workers/framework-guides/web-apps/nextjs/
- Static Next.js on Cloudflare Pages: https://developers.cloudflare.com/pages/framework-guides/nextjs/deploy-a-static-nextjs-site/
