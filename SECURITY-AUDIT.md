# Security Audit — robinson-cursor.com

**Date:** 2026-12-01  
**Auditor:** Automated (Claude Code scheduled task)  
**Scope:** `/home/user/robinson-cursor` — full repository

---

## Summary

| Severity | Count |
|----------|-------|
| Critical | 1     |
| High     | 10    |
| Medium   | 2     |
| Low      | 3     |
| **Total** | **16** |

**Action required:** The critical finding (RCE in Astro's image optimization, CVSS 9.8) and multiple high-severity vulnerabilities all share the same fix: upgrade `astro` to `^7.4.13`.

---

## 1. Dependency Vulnerabilities (npm audit)

### Critical

| Package | Advisory | Description | CVSS |
|---------|----------|-------------|------|
| `astro` | [GHSA-26w7-cxv4-gfx2](https://github.com/advisories/GHSA-26w7-cxv4-gfx2) | Remote code execution through AVIF image optimization | 9.8 |

**Impact:** An attacker who can influence image inputs to Astro's build pipeline (e.g. via a malicious AVIF file) can achieve remote code execution. For a build-time static site this applies during CI/CD and local builds, not at the served site. Still critical — a supply-chain or build-environment compromise is possible.

**Fix:** `npm install astro@^7.4.13`

---

### High

| Package | Advisory | Description |
|---------|----------|-------------|
| `astro` | [GHSA-98hj-9722-w3j8](https://github.com/advisories/GHSA-98hj-9722-w3j8) | Reflected/Stored XSS via unescaped `<script>`/`<style>` in JSX/MDX rendering |
| `astro` | [GHSA-376h-93r7-7g6f](https://github.com/advisories/GHSA-376h-93r7-7g6f) | Authorization bypass from missing path-segment boundary check |
| `devalue` | [GHSA-9rgm-9g3h-6x36](https://github.com/advisories/GHSA-9rgm-9g3h-6x36) | DoS via malformed input (Svelte devalue, transitive via astro) |
| `esbuild` | (via astro) | Multiple vulnerabilities in bundled esbuild |
| `sharp` | (via astro) | Vulnerabilities in image processing (transitive) |
| `svgo` | [GHSA-w27v-7q3p-w38r](https://github.com/advisories/GHSA-w27v-7q3p-w38r) | `removeScripts` allows executable links via namespace/control-char bypasses |
| `svgo` | [GHSA-4vpr-x523-8j87](https://github.com/advisories/GHSA-4vpr-x523-8j87) | `removeScripts` incompletely sanitizes HTML in SVG `foreignObject` elements |
| `vite` | [GHSA-587h-7wmj-h5pm](https://github.com/advisories/GHSA-587h-7wmj-h5pm) | `launch-editor`: `fs.existsSync()` check bypass on Windows (code execution) |
| `vite` | [GHSA-9jrq-w75r-8gcw](https://github.com/advisories/GHSA-9jrq-w75r-8gcw) | Cross-origin script execution via custom middleware |
| `zod` | [GHSA-mrhx-c7xc-m3w5](https://github.com/advisories/GHSA-mrhx-c7xc-m3w5) | DoS via oversized constrained collections (CVSS 7.5) |

**Fix:** All are resolved by upgrading `astro` to `^7.4.13`.

---

### Low

| Package | Advisory | Description |
|---------|----------|-------------|
| `astro` | [GHSA-mh32-jxcr-mh9f](https://github.com/advisories/GHSA-mh32-jxcr-mh9f) | XSS via attribute injection in dynamic tag names |
| `astro` | [GHSA-7pw4-f3q4-r2p2](https://github.com/advisories/GHSA-7pw4-f3q4-r2p2) | XSS via unescaped `transition:*` directive values on hydrated islands |

**Fix:** Resolved by upgrading `astro` to `^7.4.13`.

---

## 2. Outdated Dependencies

| Package | Specified in package.json | Current (lock) | Latest |
|---------|--------------------------|---------------|--------|
| `astro` | `^6.4.8` | ~6.x | 7.4.13 |

`astro` is **1 major version behind**. The `^6.4.8` pin prevents upgrade to v7 where all CVEs are fixed.

**Fix:** Update `package.json` to `"astro": "^7.4.13"` and run `npm install`.

---

## 3. Code Security Patterns

### Medium — `innerHTML` with `marked.parse()` output

**File:** `projects/day-030-out-of-africa/main.js:1908`

```js
wrap.innerHTML = marked.parse(md);
```

Where `md` is fetched from `fetch("CHANGELOG.md")` on the same origin. Currently low actual risk (same-origin, controlled content), but `marked` without a sanitizer will pass through raw HTML including `<script>` tags if the Markdown source is ever compromised.

**Recommendation:** Use `marked` with a sanitizer, or use `DOMPurify.sanitize(marked.parse(md))` before assigning to `innerHTML`. Alternatively use `textContent` for plain text sections.

---

### Medium — Multiple `innerHTML` assignments with template literals

**Files:**
- `projects/day-030-out-of-africa/main.js` (many occurrences, lines ~1258–1952)
- `projects/day-029-1919-1-337/main.js:342`
- `projects/day-028-klangkosmos/main.js:802,814,842,853`

Most assignments use static HTML or data from internal structures. However, any `innerHTML` assignment that includes externally fetched strings (artist names, event labels, etc.) should be reviewed individually to ensure no user-controlled or external data is interpolated unsanitized.

**Recommendation:** Audit each `innerHTML` usage in project files to confirm no unescaped external strings are interpolated. Consider a DOMPurify wrapper for all dynamic HTML assembly.

---

## 4. API / Backend Security

### Low — No rate limiting on `/api/feedback`

**File:** `functions/api/feedback.js`

The POST `/api/feedback` endpoint has no rate limiting. An attacker could spam submissions, filling the KV namespace and triggering many email notifications.

**Recommendation:** Add Cloudflare rate limiting via the Pages dashboard (Rules → Rate Limiting) targeting `POST /api/feedback`, e.g. 10 requests per IP per minute.

---

### Low — KV storage key returned to caller

**File:** `functions/api/feedback.js` (response body)

```js
return jsonResponse({ ok: true, key });
```

The KV key is returned in the response. This is unnecessary — the client needs only `{ ok: true }` — and leaks internal storage key structure.

**Recommendation:** Return `{ ok: true }` only, omit the `key` field.

---

### Low — Personal email hardcoded as fallback

**File:** `functions/api/feedback.js:line ~52`

```js
const to = env.FEEDBACK_NOTIFY_TO || "mareisen@pm.me";
```

A personal email address is hardcoded as a fallback. If the Cloudflare env var `FEEDBACK_NOTIFY_TO` is ever unset, this exposes the address in the public source code and in any notification emails.

**Recommendation:** Remove the hardcoded fallback; return a 500 or silently skip email if `FEEDBACK_NOTIFY_TO` is not configured.

---

## 5. Configuration Review

| Check | Status |
|-------|--------|
| `.env` files in `.gitignore` | ✅ `.env`, `.env.production`, `projects/day-002-music-charts/.env` all gitignored |
| `.env` files committed | ✅ Not tracked in git |
| Dockerfile | N/A — no Docker usage |
| API keys hardcoded | ✅ None found (RESEND_API_KEY correctly read from env) |
| KV Namespace ID in wrangler.jsonc | ℹ️ Exposed (`d3bd92095a4542698d19734f15ad4bf7`) — this is not a secret but is worth noting |

---

## Recommended Actions (Priority Order)

1. **[Critical — do now]** Upgrade `astro` from `^6.4.8` to `^7.4.13`:
   ```bash
   npm install astro@^7.4.13
   # then verify:
   npm audit
   ```
   This single upgrade resolves the Critical RCE and all 10 High findings.

2. **[Medium]** Add `DOMPurify` before all `innerHTML = marked.parse(...)` assignments in project files.

3. **[Low]** Add Cloudflare rate limiting rule for `POST /api/feedback`.

4. **[Low]** Remove `key` from the feedback API response body.

5. **[Low]** Remove hardcoded personal email fallback from `functions/api/feedback.js`.
