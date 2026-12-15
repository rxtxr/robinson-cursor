# Security Audit — robinson-cursor

**Date:** 2026-12-15
**Previous audit:** 2026-10-27
**Tool versions:** npm audit 10.x, manual code review

---

## Summary

| Severity | Count | Change vs. 2026-10-27 |
|---|---|---|
| Critical | 1 | → (unchanged) |
| High | 10 | → (unchanged) |
| Moderate | 2 | ↑ (was 0) |
| Low | 1 | ↓ (was 4) |

**⚠ CRITICAL findings present — escalation unresolved since 2026-10-27.**

---

## 1. Dependency Vulnerabilities (npm)

Dependencies: `astro ^6.4.8`, `marked ^18.0.0`, `sharp ^0.34.5`.

### CRITICAL

| Package | Advisory | Description |
|---|---|---|
| `astro` | GHSA-54298, XSS via spread attrs, transition dirs, View Transitions | Multiple XSS vectors in Astro framework: unescaped spread attribute names, transition:* directives, View Transition animation properties, and script/style content in JSX/MDX |
| `astro` | RCE via AVIF image optimization | Remote code execution through AVIF image optimization endpoint |
| `astro` | Authorization bypass | Missing path-segment boundary check when stripping configured `base` allows auth bypass |

> **Impact:** XSS vulnerabilities are live-site risks since robinson-cursor.com is public. The AVIF RCE and auth bypass affect Astro's SSR/image endpoints.

### HIGH

| Package | Advisory | Description |
|---|---|---|
| `astro` (via `sharp`) | CVE-2026-33327, CVE-2026-33328, CVE-2026-35590, CVE-2026-35591 | Vulnerabilities in `libvips` bundled with sharp |
| `astro` (via `sharp`) | GHSA-g89c-p67h-r497, GHSA-2jg2-4ch7-h545 | Vulnerabilities in `libheif` bundled with sharp |
| `sharp` | CVE-2026-96889 | Vulnerability in `librsvg` dependency |
| `astro` (via `devalue`) | 8 advisories incl. DoS, memory, unhandled rejections | Svelte devalue: DoS via malformed input, shared memory serialization, quadratic expansion |
| `astro` (via `vite`) | GHSA-698v-4r3x-3vcv, GHSA-r825-w8mm-5pxw, GHSA-587h-7wmj-h5pm, GHSA-9jrq-w75r-8gcw, GHSA-rq7h-c2jc-7f22 | Vite: launch-editor command execution, fs.deny bypass, cross-origin script execution |
| `astro` (via `zod`) | ZSA-2026-xxx | Zod: memory exhaustion validating oversized constrained collections |
| `astro` (via `js-yaml`) | 2 advisories | Quadratic CPU consumption in !!omap resolution |
| `astro` (via `smol-toml`) | 2 advisories | DoS via malformed TOML; quadratic parse time |
| `nanoid` | GHSA-28wg-ghj8-5hjv, GHSA-2v37-7h3g-55p8 | Non-secure generators loop indefinitely with negative or zero size |
| `postcss` | GHSA-fxqj-rqcc-2cmp, GHSA-r28c-9q8g-f849 | Path traversal via sourceMappingURL; arbitrary `.map` file disclosure |
| `source-map-js` | GHSA-68fv-2mgg-jv7q | Event-loop DoS through indexed source-map section offsets |

### MODERATE

| Package | Advisory | Description |
|---|---|---|
| `astro` (via `css-what`) | 3 advisories | css-what: scope-escape/CSS injection; stack overflow from deeply nested selectors |
| `astro` (via `svgo`) | 4 advisories | SVGO: removeScripts leaves executable scripts; CSS injection via foreignObject |

### LOW

| Package | Advisory | Description |
|---|---|---|
| `esbuild` | GHSA-esbuild-windows | Arbitrary file read when running dev server on Windows |

---

## 2. Outdated Dependencies

| Package | Pinned range | Latest |
|---|---|---|
| `astro` | `^6.4.8` | 7.5.1 (major — breaking) |
| `marked` | `^18.0.0` | 18.4.2 |

Astro 7 is a major version; migration guide required. `marked` update is a safe point release.

---

## 3. Code Security Patterns

### Findings

| File | Line | Pattern | Risk |
|---|---|---|---|
| `src/pages/projects/[slug].astro` | 193 | `blackout.innerHTML = '<div>...</div>'` | Low — static string, no user input interpolated |
| `src/pages/index.astro` | 159 | `blackout.innerHTML = '<div>...</div>'` | Low — static string, no user input interpolated |

Both `innerHTML` assignments use hardcoded strings with no dynamic/user-controlled data. No XSS risk in current form, but pattern should be maintained carefully as the page evolves.

**No hardcoded secrets or API keys found.**
**No `eval()` usage found.**

---

## 4. Configuration Review

- **`.gitignore`** excludes `.env`, `.env.production`, and `projects/day-002-music-charts/.env`. ✅
- **No `.env` files committed** (day-002 `.env` is gitignored). ✅
- **No Dockerfile** present. ✅
- **`day-018-booyaka`** dev script uses `--cors` flag on `http-server` — wide-open CORS on a local dev tool, acceptable for local use only.

---

## 5. Recommended Actions

### Immediate (Critical)

1. **Upgrade `astro`** to latest `^6.x` patch first, then evaluate Astro 7 migration:
   ```
   npm update astro
   ```
   The XSS vulnerabilities (spread attrs, transition directives, View Transitions) are exploitable on the live public site — prioritize this.

2. **Upgrade `sharp`** to latest `^0.34.x`:
   ```
   npm update sharp
   ```
   Fixes `libvips`, `libheif`, and `librsvg` CVEs in image processing.

### Short-term (High)

3. Update `marked` to `18.4.2` — safe minor update:
   ```
   npm update marked
   ```

4. Update `postcss`, `nanoid`, `source-map-js` via `npm update`.

5. Evaluate Astro 7 migration — it fixes the majority of the high-severity transitive vulnerabilities through updated bundled deps (vite, devalue, smol-toml, js-yaml).

### Deferred

6. Replace `innerHTML` assignments in `index.astro` and `[slug].astro` with `textContent` splits or DOM API calls to prevent accidental XSS if those strings ever become dynamic.

7. Remove `--cors` from `day-018-booyaka` dev script or scope it to localhost.

---

*Generated by automated weekly security scan on 2026-12-15.*
