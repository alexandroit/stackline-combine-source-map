# Changelog

## 1.0.6 - 2026-12-18

- Development and build dependencies moved to fixed releases: `brace-expansion` 5.1.6 (CVE-2026-102277), `cross-spawn` 7.1.2 (CVE-2026-137197, CVE-2026-137198), `glob` 14.0.9 (CVE-2026-137196), `minimatch` 11.0.18 (CVE-2026-118764, CVE-2026-140006).
- CI and release builds run on the Node.js 24.24.0 security release (Node.js 22 and 26 lanes moved to 22.24.0 and 26.15.1 where tested).
- `npm audit` of the development install reports 0 vulnerabilities (previously 9).

## 1.0.3 - 2026-09-29

- Replace `@jridgewell/resolve-uri` with exact alias `npm:@stackline/resolve-uri@1.0.0`, preserving existing import names.
- Replace `@jridgewell/trace-mapping` with exact alias `npm:@stackline/trace-mapping@1.0.0`, preserving existing import names.
- Preserve the public API and existing runtime/compiler compatibility.

## [1.0.2] - 2026-09-28

- Organize package documentation, preserve API and migration examples, and add Stackline community links.
- Improve package discovery keywords with precise domain terms and `stackline`.
- Pin GitHub Actions release tooling and require an explicit missing-version response before publication.


All notable changes to this project are documented here.

## 1.0.1 - 2026-08-25

### Added

- Public interactive documentation running the production browser bundle.
- Machine-readable `llms.txt` and `llms-full.txt` references.
- Gold-standard repository metadata, issue templates, pinned CI, CodeQL, and
  immutable release automation with checksums and SBOM output.

### Changed

- Pointed package metadata to the canonical Alexandro.Net documentation.

The JavaScript implementation and public API are unchanged from `1.0.0`.

## 1.0.0 - 2026-08-24

### Added

- Native ESM entry point alongside the compatible CommonJS API.
- TypeScript declarations compatible with TypeScript 3.9 and newer.
- Browser distribution and install smoke tests.
- Indexed source-map support through a synchronous mappings engine.
- Regression, differential, malformed-input, package, and version-matrix tests.

### Changed

- Replaced the 2017 mapping consumer with `@jridgewell/trace-mapping`.
- Replaced legacy source-map helpers with Stackline-maintained aliases.
- Replaced host-dependent path handling with portable URI/path resolution.
- Removed the global, unbounded memoization cache.

### Fixed

- Offset objects with null prototypes or shadowed `hasOwnProperty` values.
- Inline maps whose first source content is empty or null but another source is
  embedded.
- Windows drive paths, UNC paths, backslashes, and uppercase/custom URI schemes.
- Dangerous source names including `__proto__`, `prototype`, and `constructor`.
- Potentially quadratic source-map comment scanning on malformed multiline
  input inherited from the legacy parser path.
