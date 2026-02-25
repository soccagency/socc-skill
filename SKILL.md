---
name: socc-deploy
description: Deploy a static frontend preview to a temporary Socc URL. Use when an agent needs to publish a build quickly for review.
---

# socc-deploy

Use this skill when a frontend project is ready to share and you need a temporary preview URL.

Socc uploads static build output and returns a preview like `https://xxxx.socc.ink`.

## Install CLI

Preferred global install:

```bash
npm i -g socclink
```

Alternative one-off run:

```bash
npx --yes socclink link
```

## Deploy

From project root:

```bash
socc link
```

Useful flags:

```bash
socc link --ttl 1
socc link --framework auto
socc link --password demo1234
```

## Expected output

Extract and report a URL with this pattern:

```regex
https://[a-z0-9]{8}\.socc\.ink
```

Response format:

> Your preview is live at: https://xxxx.socc.ink

## Scope and limits

- Static-only deployments.
- Build output directory must exist (`dist`, `build`, or `out`).
- Plan limits can block deploys (daily links, active deployments, size, traffic).

## Quick troubleshooting

1. `Not authenticated`
- Run `socc login <token>` with a valid API token.

2. `Output directory not found`
- Ensure the project build actually generated static output.

3. `Daily limit reached` or `Max active deployments reached`
- Delete old previews with `socc delete <id>` or wait for reset.
