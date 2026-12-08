# Security Audit — robinson-cursor

**Date:** 2026-12-08
**Previous audit:** 2026-10-27
**Tool versions:** npm audit, manual code review

---

## Summary

| Severity | Count |
|----------|-------|
| **Critical** | **1** |
| High     | 10    |
| Moderate | 7     |
| Low      | 1     |
| **Total**| **19**|

> ⚠ **CRITICAL finding**: Astro RCE via AVIF image optimization (CVSS 9.8) — upgrade required.

**Code patterns:** 1 low-risk finding (`marked.parse()` → `innerHTML` from local fetch).
**Configuration:** Clean — `.env` properly gitignored, no CORS misconfiguration found.

---

## 1. Dependency Vulnerabilities (npm)

### Critical

#### `astro < 7.2.8` — Remote Code Execution via AVIF Image Optimization (CVSS 9.8)
- **GHSA-26w7-cxv4-gfx2**: Processing a malicious AVIF image during build or at request
  time can trigger an out-of-bounds write in the underlying image library, leading to RCE.
  Out-of-bounds read/write in the image pipeline (CWE-125, CWE-787).
- **Current version:** `^6.4.8` (6.x)
- **Fix:** Upgrade `astro` to `>= 7.2.8`. This is a **major version upgrade (6→7)**.
  Review the [Astro v7 migration guide](https://docs.astro.build/en/guides/upgrade-to/v7/)
  before upgrading.

**Additional Astro XSS issues fixed in 7.x:**
- **GHSA-f48w-9m4c-m7f5** (Moderate): XSS via unescaped spread attribute names in
  `renderHTMLElement`.
- **GHSA-7pw4-f3q4-r2p2** (Low): XSS via unescaped `transition:*` directive values on
  hydrated islands.
- **GHSA-4g3v-8h47-v7g6** (Moderate): XSS via unescaped View Transition animation properties.
- **GHSA-376h-93r7-7g6f** (Moderate): Authorization bypass from missing path-segment
  boundary check when stripping configured base.
- **GHSA-98hj-9722-w3j8** (Moderate): XSS via unescaped `<script>`/`<style>` tag content
  in JSX/MDX rendering.
- **GHSA-mh32-jxcr-mh9f** (Low): XSS via attribute injection in dynamic tag names.
- **GHSA-r3h5-4585-7x3w** (Moderate): Image endpoint path traversal on case-sensitive
  filesystems.

### High

#### `sharp < 0.35.5`
- **GHSA-f88m-g3jw-g9cj** (HIGH): Inherited vulnerabilities in libvips:
  CVE-2026-33327, CVE-2026-33328, CVE-2026-35590, CVE-2026-35591.
- **GHSA-rgj7-g3m4-5g8c** (HIGH): Vulnerabilities in libheif.
- **GHSA-wq5f-xc86-pv6w** (HIGH): Vulnerability in librsvg dependency CVE-2026-96889 (use-after-free).
- **Current version:** `^0.34.5`
- **Fix:** Upgrade `sharp` to `^0.35.5`. Minor version upgrade — low migration risk.

#### `devalue <= 5.9.2`
- **GHSA-j22f-vq7h-c4qm** (HIGH): `stringify`/`uneval` serialize shared memory (information
  disclosure, CVSS 7.5).
- **GHSA-mcm9-63f2-9j32** (HIGH): Repeated primitive strings cause quadratic expansion in
  `uneval` (DoS).
- **GHSA-x5rw-q4pp-hg5g** (HIGH): `stringifyAsync` can cause unhandled rejection.
- **GHSA-r9w8-h9r3-54w4** (HIGH): Custom ArrayBuffer revivers bypass typed-array allocation
  validation.
- **Fix:** Upgrade via `astro` v7 (which pulls in updated `devalue`).

#### `svgo >= 4.0.0 < 4.1.0`
- **GHSA-2p49-hgcm-8545** (HIGH, CVSS 8.2): `removeScripts` plugin leaves some executable
  scripts intact (XSS).
- **GHSA-w27v-7q3p-w38r** (HIGH, CVSS 8.2): `removeScripts` allows executable links through
  namespace and control-character bypasses.
- **Fix:** Upgrade to `>= 4.1.0` via npm override.

#### `js-yaml >= 4.0.0 < 4.3.1`
- **GHSA-5p4m-2wfm-xmqj** (HIGH, CVSS 7.5): Quadratic CPU consumption in `!!omap` resolution.
- **GHSA-2883-xcg3-v3hh** (HIGH, CVSS 7.5): `maxTotalMergeKeys` does not limit CPU use for
  empty merge sources.
- **Fix:** Upgrade to `>= 4.3.2` via npm override.

#### `zod < 4.6.6`
- **GHSA-mrhx-c7xc-m3w5** (HIGH, CVSS 7.5): Memory exhaustion while validating oversized
  constrained collections.
- **Fix:** Upgrade to `>= 4.6.6` via npm override.

#### `vite >= 7.0.0 <= 7.3.6`
- **GHSA-587h-7wmj-h5pm** (HIGH): `launch-editor` `fs.existsSync()` check bypassed on Windows.
- **GHSA-698v-4r3x-3vcv** (Moderate): `escapeCmdArgs()` omits `%` escaping on Windows.
- **Fix:** Upgrade to `>= 7.3.7` via npm override.

#### `postcss <= 8.5.17`
- **GHSA-r28c-9q8g-f849** (HIGH, CVSS 7.5): Path traversal in source map auto-loading.
- **Fix:** Upgrade to `>= 8.5.18` via npm override.

#### `source-map-js >= 1.0.0 < 1.2.2`
- **GHSA-68fv-2mgg-jv7q** (HIGH, CVSS 7.5): Event-loop DoS through indexed source-map
  section offsets.
- **Fix:** Upgrade to `>= 1.2.2` via npm override.

#### `nanoid < 3.3.16`
- **GHSA-28wg-ghj8-5hjv** (HIGH): Non-secure generators loop indefinitely with negative size.
- **GHSA-2v37-7h3g-55p8** (HIGH): Custom generators loop indefinitely when size is zero.
- **Fix:** Upgrade to `>= 3.3.18` via npm override.

#### `smol-toml <= 1.7.0`
- **GHSA-7w5x-hrqm-74c2** (HIGH): DoS via malformed TOML documents.
- **Fix:** Upgrade via `astro` v7.

---

## 2. Outdated Dependencies

| Package | Pinned | Latest | Gap |
|---------|--------|--------|-----|
| `astro` | `^6.4.8` | 7.4.14 | **1 major** (also fixes Critical CVE) |
| `sharp` | `^0.34.5` | 0.35.5 | minor |
| `marked` | `^18.0.0` | 18.4.1 | patch |

---

## 3. Code Security Patterns

### Low — `marked.parse(md)` output assigned to `innerHTML`
**File:** `projects/day-030-out-of-africa/main.js:1908`

```js
wrap.innerHTML = marked.parse(md);
// md is fetched from: fetch("CHANGELOG.md")
```

`marked` does not sanitize HTML by default. The source (`CHANGELOG.md`) is a local static
file bundled with the project, so the XSS risk is low — no attacker-controlled input flows
into this path in normal operation. However, if `CHANGELOG.md` were tampered with (e.g.
via a supply-chain attack on the deployed build), it could inject scripts.

**Recommendation:** Add `marked` sanitization options or use `DOMPurify.sanitize()`:
```js
wrap.innerHTML = DOMPurify.sanitize(marked.parse(md));
```

No other concerning `innerHTML` patterns found — all other usages in `main.js` clear
elements (`= ""`) or use fully static string literals.

---

## 4. Configuration

- `.env` files are correctly gitignored (`.gitignore` lines 17–18 and project-specific
  entry for `day-002-music-charts`).
- No hardcoded API keys or tokens found in `src/` or `projects/`.
- No CORS misconfiguration found in `astro.config.mjs` or `wrangler.jsonc`.

---

## 5. Recommended Actions

| Priority | Action |
|----------|--------|
| P0 | Upgrade `astro` → `^7.2.8` or later (fixes Critical RCE CVSS 9.8 + 7 XSS issues) |
| P1 | Upgrade `sharp` → `^0.35.5` (fixes 3 High libvips CVEs) |
| P2 | Add npm overrides for `svgo`, `js-yaml`, `zod`, `vite`, `postcss`, `source-map-js`, `nanoid` |
| P3 | Add `DOMPurify` sanitization around `marked.parse()` → `innerHTML` in `day-030` |

**Astro v7 upgrade** will transitively fix most transitive-dependency issues
(`devalue`, `smol-toml`, `vite`, `postcss`, etc.) as Astro v7 ships with updated peers.

**Quick wins via `package.json` overrides** (for deps not covered by the astro upgrade):
```json
"overrides": {
  "postcss": ">=8.5.18",
  "source-map-js": ">=1.2.2",
  "nanoid": ">=3.3.18"
}
```

---

*Scan performed by automated security audit. Previous audit: 2026-10-27.*
