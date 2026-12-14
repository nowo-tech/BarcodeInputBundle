# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/).

## Table of contents

- [[Unreleased]](#unreleased)
- [[1.2.2] - 2026-12-13](#122---2026-12-13)
- [[1.2.1] - 2026-11-26](#121---2026-11-26)
- [[1.2.0] - 2026-11-23](#120---2026-11-23)
- [[1.1.4] - 2026-10-25](#114---2026-10-25)
- [[1.1.3] - 2026-10-20](#113---2026-10-20)
- [[1.1.2] - 2026-10-20](#112---2026-10-20)
- [[1.1.1] - 2026-10-13](#111---2026-10-13)
- [[1.1.0] - 2026-10-13](#110---2026-10-13)
- [[1.0.4] - 2026-10-13](#104---2026-10-13)
- [[1.0.3] - 2026-10-09](#103---2026-10-09)
- [[1.0.2] - 2026-09-27](#102---2026-09-27)
- [[1.0.1] - 2026-09-24](#101---2026-09-24)
- [[1.0.0] - 2026-08-27](#100---2026-08-27)

## [Unreleased]

### Documentation

- REQ-RUNTIME-004: new "Runtime settings" section in docs/CONFIGURATION.md. None of the settings is DB-capable (they
  are `BarcodeType` option defaults; `max_length` is a fail-closed input bound treated as a security control, the rest
  is input normalisation, scanner hints, presentation or theme wiring), so the bundle has no settings port and no
  `runtime_settings` option. No code change.

## [1.2.2] - 2026-12-13

### Changed

- PHP 8.6 and Symfony 8.2 support in CI (both stable, no allowed failures): `composer.json` allows PHP below 8.7 (was below 8.6) and `.github/workflows/forward-compat.yml` runs PHP 8.6 / Symfony 8.1 and PHP 8.5 / Symfony 8.2 cells.
- Demo: Symfony 8.2.

[1.2.2]: https://github.com/nowo-tech/BarcodeInputBundle/releases/tag/v1.2.2

## [1.2.1] - 2026-11-26

### Fixed

- The `📦 [name] script loaded` console banner now prints once per page, even when the script is loaded twice: per-name once-guard (a `Set` on `globalThis`) in `logger.ts`, with a Vitest test and rebuilt assets (REQ-ASSETS-005).

[1.2.1]: https://github.com/nowo-tech/BarcodeInputBundle/releases/tag/v1.2.1

## [1.2.0] - 2026-11-23

### Changed

- CI: new `release-gates` job in `.github/workflows/ci.yml` runs the `make release-check` gates (`rector-dry`, `validate-phpdoc`, `validate-translations`, `check-twig-extra`) on every full-mode push and PR, so they no longer fail only at release time. CI only, no bundle change.
- `BarcodeTypeHostPathsTest`: null-safe coalesce (Rector `TernaryToNullsafeCoalesceRector`) so `make rector-dry` passes. Test only, no bundle change.
- Demo: runs in UiKit's demo platform shell (`nowo-tech/ui-kit-bundle` ^2.60); the demo's own header is gone and the pages use the shell page headers and section cards. Demo only, no bundle change.
- Demo uses the UiKit base style and FormKit forms (REQ-DEMO-014/015)
- **Console**: the script-loaded line of `barcode-input.js` now reads `📦 [barcode-input] script loaded, build: 2026-11-23 14:05 UTC`: a readable UTC build time instead of the opaque source hash. The time comes from the committed `build-info.json` (`{sourceHash, builtAt}`): the source hash stays the change detector, `builtAt` is reused while the sources are unchanged and renewed only when they change, so rebuilding unchanged sources never rewrites the committed assets (no wall-clock stamp, no git date).

### Fixed

- Demo forms render a CSRF token

### Documentation

- REQ compliance sweep 2026-11-16: USAGE table of contents lists "Known limitations" (REQ-DOCS-005); Dependabot also tracks the demo Playwright `e2e/` npm dependencies (REQ-GH-002).
- USAGE: new section "Using it from a DDD / hexagonal application" (string property vs command DTO with a value-object model transformer, known limitations).

### Tests

- REQ-RUNTIME-002: `WorkerKeptAliveKernelTest` renders and submits a host form 1000 times in ONE kernel without any reset, alternating two inputs and locales, and asserts no state carries over and flat memory. `docs/FRANKENPHP-WORKER-AUDIT.md` refreshed (version, test, reset-false statement, rule 7).
- `BarcodeTypeHostPathsTest`: the field bound to an entity-like string property (standard host) and to a command DTO holding a value object through a model transformer (DDD host).

### Added

- **Console**: quiet switch for the script-loaded line: `<html data-nowo-console="quiet">` or `globalThis.NOWO_CONSOLE = 'quiet'` prints nothing. The default is unchanged.

[1.2.0]: https://github.com/nowo-tech/BarcodeInputBundle/releases/tag/v1.2.0

## [1.1.4] - 2026-10-25

Reproducible JS bundle: the build stamp is a hash of the sources instead of the build time. See [UPGRADING](UPGRADING.md#to-114).

### Changed

- **Assets:** reproducible bundle build. `__BARCODE_INPUT_BUILD_TIME__` now holds a build id (a hash of the TypeScript/CSS sources and `pnpm-lock.yaml`) instead of the build time, so rebuilding unchanged sources (`make assets`, `make release-check`) no longer rewrites the committed JS; the console line reads `script loaded, build: <id>`.
- **Demo (REQ-TWIG-003):** `barcode_demo/show.html.twig` renders the form through the child loop (`{% for child in form %}` + `form_row(child)`) instead of `form_row(form.barcode)`.

[1.1.4]: https://github.com/nowo-tech/BarcodeInputBundle/releases/tag/v1.1.4

## [1.1.3] - 2026-10-20

Release-check chain, TypeScript coverage gate, demo smoke HTTP 200, demo Caddyfile path, PHPDoc. See [UPGRADING](UPGRADING.md#to-113).

### Changed

- Makefile: new `help` target (default goal) listing targets in the canonical block order (REQ-MAKE-001); `release-check` now starts with `ensure-up` and runs `check-no-raw-html-form` and `validate-translations` (REQ-MAKE-002).
- `validate-translations` also checks translation key parity across the 7 bundle locales and the demo locales (`.scripts/check-translation-key-parity.py`, REQ-MAKE-004).
- Demo smoke (`make demo-smoke`) follows redirects and requires a final HTTP 200 instead of any 2xx/3xx (REQ-TEST-011).
- TypeScript coverage gate: Vitest thresholds of 90% (lines, statements, functions, branches) and a new CI `frontend` job running `pnpm run test:coverage` and the build; new tests for the camera scanner, the DOM observer, the custom element lifecycle, the standalone entry and the logger (REQ-TEST-003).
- PHPDoc on every class and public method (REQ-CS-001).
- `.github/SECURITY.md` follows the canonical policy template (duplicated sections removed, REQ-SEC-003).
- Scrutinizer builds with Node 22 (Node 16 is EOL and below the Vite/Vitest requirement, REQ-CI-002).

### Fixed

- Demo entrypoint copies the mode-specific Caddyfile to `/etc/frankenphp/Caddyfile`, the file `frankenphp run` actually reads (it used `/etc/caddy/Caddyfile`, so worker-mode edits were ignored until rebuild) (REQ-DEMO-010).
- `.scripts/check-no-cursor-coauthor.sh` also runs inside git worktrees (`.git` file instead of directory).
- `pnpm install --frozen-lockfile` works again: the `vite` override is scoped to `vite@<6.4.3` so it no longer rewrites the direct `vite` dev dependency (the lock file was out of sync with `package.json`).

[1.1.3]: https://github.com/nowo-tech/BarcodeInputBundle/releases/tag/v1.1.3

## [1.1.2] - 2026-10-20

Dependency refresh (bundle and demos), php-cs-fixer ParallelConfig(2). See [UPGRADING](UPGRADING.md#to-112).

### Changed

- Dependencies refreshed (Composer and pnpm/npm lock files of the bundle and its demos, campaign 2026-10-19); shipped assets rebuilt.
- `.php-cs-fixer.dist.php`: `new ParallelConfig(2)` (REQ-CS-001).
- Documentation: wave-1 REQ compliance — README documentation list order, canonical issue and pull request templates, CONTRIBUTING Cursor Agent settings (REQ-IDE-006), tables of contents in long docs, DEMO-FRANKENPHP development/production/troubleshooting sections linked from the demo README, commented demo `.env.example`, demo compose project name `barcode-input-bundle-demo-symfony-8`.

[1.1.2]: https://github.com/nowo-tech/BarcodeInputBundle/releases/tag/v1.1.2

## [1.1.1] - 2026-10-13

### Changed

- CI: the test matrix now includes Symfony 6.4, the lowest version allowed by `composer.json`.
- CI: new `Demo smoke` workflow (`make demo-smoke`: boots the Symfony 8 demo and checks HTTP 2xx/3xx) on tags, weekly and on demand, like the sibling form bundles.
- Development: `vitest` and `@vitest/coverage-v8` upgraded to 4.x (the `@zxing/browser` constructor mock now uses a `function` implementation).
- Demo: regenerated `config/reference.php` (strict `form_theme` enum).
- Tests: unsupported model values of `BarcodeValueTransformer::transform()` moved to a data provider so PHPStan passes (the inline `/* @var mixed */` cast was not a PHPDoc).

[1.1.1]: https://github.com/nowo-tech/BarcodeInputBundle/releases/tag/v1.1.1

## [1.1.0] - 2026-10-13

### Fixed

- The bundle prepended `framework.assets.packages` even when `symfony/asset` was not installed, which broke container compilation (`assets` config requires the component). `symfony/asset` is now a dependency and the prepend is guarded with `class_exists(Package::class)`.
- `BarcodeValueTransformer` no longer silently truncates submitted values longer than `max_length`: the field becomes invalid ("This value is too long…") instead. Existing model values are no longer truncated when rendered.
- `BarcodeValueTransformer::transform()` now renders `int`, `float` and `Stringable` model values instead of an empty string.

### Changed

- `form_theme` is now an enum: unknown values are rejected at config time (they used to fall back silently to `form_div_layout.html.twig`).
- `formats` (bundle config and the `formats` form option) only accepts supported symbologies (`ean_13`, `ean_8`, `upc_a`, `upc_e`, `code_128`, `code_39`, `itf`, `codabar`) and must not be empty.
- Minimum Symfony version raised from 6.0 to **6.4** (`^6.4 || ^7.0 || ^8.0`); older 6.x releases were never tested.

[1.1.0]: https://github.com/nowo-tech/BarcodeInputBundle/releases/tag/v1.1.0

## [1.0.4] - 2026-10-13

### Changed

- Development: `composer.json` pins `config.platform.php` to 8.2.0 so the committed lock stays installable on the minimum PHP; CI overrides the platform per matrix cell.

### Dependencies

- `vite` 8.3.2 → 8.3.4 (frontend tooling; #29).
- `happy-dom` 20.14.5 → 20.14.6 (frontend tooling; #31).
- `@types/node` 26.6.4 → 26.6.5 (frontend tooling; #30).

[1.0.4]: https://github.com/nowo-tech/BarcodeInputBundle/releases/tag/v1.0.4

## [1.0.3] - 2026-10-09

### Added

- **REQ-DEMO-013:** Playwright e2e under `demo/symfony8/e2e/` (`make test-e2e`), `demo-screenshots` target, and README gallery cropped to <nowo-barcode-input> (`docs/images/demo/overview.png`, `interaction.png`).

### Fixed

- `pnpm-lock.yaml` re-synced with `package.json` (`@types/node` ^26.6.4) so frozen-lockfile installs work again.

### Dependencies

- Bundle: Symfony 7.4 components -> v7.4.20, polyfills -> v1.43.0, `twig/twig` v3.30.0.
- Dev tooling: `phpstan/phpstan` 2.3.1, `phpstan/phpstan-phpunit` 2.1.1, `phpstan/phpstan-symfony` 2.1.0, `rector/rector` 2.7.0, `phpunit/phpunit` 11.5.57, `friendsofphp/php-cs-fixer` 3.95.27, `igor-php/igor-php` ^0.10 (v0.10.1), `nowo-tech/phpstan-frankenphp` v1.2.3.
- JS dev: Vite 8.3.2, `@types/node` 26.6.4.
- Demo (Symfony 8): Symfony v8.1.8, `twig/extra-bundle` v3.29.0, `nowo-tech/hot-reload-bundle` v1.5.4, `nowo-tech/twig-inspector-bundle` v1.1.7.

[1.0.3]: https://github.com/nowo-tech/BarcodeInputBundle/releases/tag/v1.0.3

## [1.0.2] - 2026-09-27

### Added

- **REQ-CS-008:** `igor-php/igor-php` (require-dev only), root `igor.json`, Composer/`Makefile` `igor` target, and `release-check` wiring for FrankenPHP worker-state audit.

[1.0.2]: https://github.com/nowo-tech/BarcodeInputBundle/releases/tag/v1.0.2

## [1.0.1] - 2026-09-24

### Added

- FrankenPHP worker audit documentation for sticky Kernel (`FRANKENPHP_RESET_KERNEL=false`): [FRANKENPHP-WORKER-AUDIT.md](FRANKENPHP-WORKER-AUDIT.md).
- Unit regression covering consecutive form builds on a shared `BarcodeType` instance (worker / no kernel reset).

### Changed

- `BarcodeType` copies the default `formats` array in `configureOptions()` so OptionsResolver never aliases the shared service array under FrankenPHP worker mode.
- `BarcodeValueTransformer` is a `readonly` class (equivalent immutability; properties remain constructor-injected).
- PHPStan now uses `nowo-tech/phpstan-frankenphp` `ruleset-worker-strict.neon` (includes worker rules).

### Fixed

- None (hardening and documentation only; no user-facing behaviour change).

## [1.0.0] - 2026-08-27

### Added

- Initial release of `nowo-tech/barcode-input-bundle`.
- Symfony `BarcodeType` form field with optional camera scanner (`@zxing/browser`) and keyboard-wedge scanner support.
- `BarcodeValueTransformer` for server-side normalization (trim, strip non-printable, max length).
- `BarcodeFormat` enum for supported symbologies (EAN-13/8, UPC-A/E, Code 128/39, ITF, Codabar).
- TypeScript assets (`barcode-input.js`) with `<nowo-barcode-input>` custom element and standalone IIFE.
- Multi-framework Twig form themes (Bootstrap 3/4/5, Foundation 5/6, Tailwind 2, table, Symfony default).
- Translations: **de, en, es, fr, it, nl, pt**.
- Named Symfony asset package `nowo_barcode_input` (`base_path` `/bundles/nowobarcodeinput`).
- Symfony Flex recipe and Symfony 8 FrankenPHP demo.

[1.0.1]: https://github.com/nowo-tech/BarcodeInputBundle/releases/tag/v1.0.1
[1.0.0]: https://github.com/nowo-tech/BarcodeInputBundle/releases/tag/v1.0.0
