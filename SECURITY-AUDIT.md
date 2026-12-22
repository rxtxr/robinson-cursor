# Security Audit — robinson-cursor

**Date:** 2026-12-22
**Tools:** npm audit (root, day-023-mutagen), pip-audit (day-002 scripts), grep-based code review
**Note:** Weekly audit PRs #31–#35 are still open and unmerged.

## Summary

| Severity | Count |
|---|---|
| Critical | 3 (2 root + 1 day-023) |
| High | 16 (13 root + 3 day-023) |
| Moderate | 4 |
| Low | 1 |

⚠ Critical findings present.

## 1. Dependency vulnerabilities

### Root (`npm audit`, 19 total: 2 critical, 13 high, 3 moderate, 1 low)
- **Critical:** `astro <=7.4.6`, `vite 7.0.0–7.3.7`
- **High:** `devalue`, `hast-util-from-html`, `hast-util-raw`, `http-cache-semantics`, `js-yaml`, `nanoid`, `parse5`, `postcss`, `sharp`, `smol-toml`, `source-map-js`, `svgo`, `zod`
- Fixes are available for all (`npm audit fix`; astro may need a major bump).

### projects/day-023-mutagen (5 total: 1 critical, 3 high, 1 moderate)
- **Critical:** `vite <=6.4.5`; **High:** `nanoid`, `postcss`, `source-map-js`
- Project is frozen after publication per repo rules; fix only if it is built/deployed from this dependency tree.

### projects/day-018-booyaka/kontext
- No lockfile; `npm audit` cannot run. Add a lockfile or confirm it is not deployed.

### pip
- `projects/day-002-music-charts/scripts/requirements.txt`: no known vulnerabilities

## 2. Outdated dependencies
- `astro` 6.4.8 → 7.5.3 (**1 major behind**, and the fix for the critical advisory)
- `marked`: current

## 3. Code security patterns
- No hardcoded secrets/tokens found.
- `innerHTML =` in `src/pages/index.astro:159` and `src/pages/projects/[slug].astro:193` use static strings only — OK.
- `projects/day-019-essentia-live/server.py:60,149`: `Access-Control-Allow-Origin: *` on a local dev server. Low.
- Project code (`day-030-out-of-africa/main.js`, `day-019/index.html`) uses `innerHTML`, mostly clearing or static markup. Low.
- No `eval()`, disabled TLS verification, or SQL concatenation found.

## 4. Configuration review
- No Dockerfile. `.env` and `.env.production` are gitignored; no `.env` files tracked.
- `functions/` has no CORS headers configured.

## Recommended actions
1. Upgrade `astro` to 7.x and run `npm audit fix` at the root; verify build.
2. Decide whether to touch frozen projects (day-023 deps) or exclude them from the audit.
3. Add a lockfile for `day-018-booyaka/kontext` or confirm it is unused.
4. Restrict CORS in day-019 `server.py` if it is ever exposed beyond localhost.
5. Merge or close stale audit PRs #31–#35.
