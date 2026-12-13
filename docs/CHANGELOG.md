# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## Table of contents

- [[Unreleased]](#unreleased)
- [[1.8.1] - 2026-12-13](#181---2026-12-13)
- [[1.8.0] - 2026-11-12](#180---2026-11-12)
- [[1.7.1] - 2026-11-11](#171---2026-11-11)
- [[1.7.0] - 2026-10-28](#170---2026-10-28)
- [[1.6.0] - 2026-10-21](#160---2026-10-21)
- [[1.5.0] - 2026-10-13](#150---2026-10-13)
- [[1.4.0] - 2026-10-13](#140---2026-10-13)
- [[1.3.0] - 2026-10-13](#130---2026-10-13)
- [[1.2.6] - 2026-10-09](#126---2026-10-09)
- [[1.2.5] - 2026-10-09](#125---2026-10-09)
- [[1.2.4] - 2026-09-27](#124---2026-09-27)
- [[1.2.3] - 2026-09-24](#123---2026-09-24)
- [[1.2.2] - 2026-08-19](#122---2026-08-19)
- [[1.2.1] - 2026-08-18](#121---2026-08-18)
- [[1.2.0] - 2026-07-29](#120---2026-07-29)
- [[1.1.4] - 2026-07-16](#114---2026-07-16)
- [[1.1.3] - 2026-07-16](#113---2026-07-16)
- [[1.1.2] - 2026-07-03](#112---2026-07-03)
- [[1.1.1] - 2026-06-13](#111---2026-06-13)
- [[1.1.0] - 2026-05-07](#110---2026-05-07)
- [[1.0.0] - 2026-05-07](#100---2026-05-07)

## [Unreleased]

## [1.8.1] - 2026-12-13

### Fixed

- Rector (`RecastingRemovalRector`): the redundant `(string)` cast on `base64_decode()` is gone from 7 test files. Tests only, no bundle change.

### Changed

- PHP 8.6 and Symfony 8.2 support in CI (both stable, no allowed failures): `composer.json` allows PHP below 8.7 (was below 8.6) and `.github/workflows/forward-compat.yml` runs PHP 8.6 / Symfony 8.1 and PHP 8.5 / Symfony 8.2 cells.
- Demo: runs in UiKit's demo platform shell (`nowo-tech/ui-kit-bundle` ^2.60); the demo's own header is gone and the pages use the shell page headers and section cards. Demo only, no bundle change.
- Demo uses the UiKit base style and FormKit forms (REQ-DEMO-014/015).
- Tests: drop the `assertNotFalse()` on constant `base64_decode()` fixtures, which phpstan 2.3.5 reports as always true (`staticMethod.alreadyNarrowedType`); no runtime change.
- CI: a new `release-gates` job runs `make rector-dry`, `validate-phpdoc`, `validate-translations` and `check-twig-extra` (full mode only, one matrix cell each), so a gate cannot fail only at release time. CI only, no change to the shipped bundle.

### Documentation

- REQ compliance sweep 2026-11-16: Spec Kit baseline maps the 1.8.0 output port and HTTP edge (`DocumentWriterInterface`, `DocxResponseFactory`, `DocxDownloadHeaders`; FR-EXPORT-002/003); inventory 53/53 (REQ-SPECKIT-001/003).
- Demo: Symfony 8.2.

## [1.8.0] - 2026-11-12

Target: **1.8.0** (minor). REQ-ARCH-001 rule 3: a framework-free output port. See [UPGRADING](UPGRADING.md#to-180).

### Added

- `Export\DocumentWriterInterface`: framework-free output port with `toBytes()`, `toStream($stream)`, `toFile()` and
  `toFlysystem()` (no Symfony or HTTP type in its signatures). `DocxExporter` implements it; the service alias is
  public.
- `Http\DocxResponseFactory` (HTTP edge): `streamed()` and `binaryFile()` build the download responses through
  `DocumentWriterInterface`, with the same `Content-Type` and RFC 6266 `Content-Disposition` headers as before. When
  the host aliases or decorates `DocumentWriterInterface`, the factory uses the host service.
- Docs: "Standard Symfony host" and "DDD / hexagonal host" sections in `docs/USAGE.md`, linked from the README.

### Deprecated

- `Export\ExporterInterface` (and its service alias) and `DocxExporter::toStreamResponse()` /
  `DocxExporter::toBinaryResponse()`: use `DocumentWriterInterface` and `DocxResponseFactory`. Removed in 2.0. The
  deprecated methods behave as before and now trigger a deprecation.

### Tests

- `DocumentWriterEquivalenceTest`: the new methods produce the same DOCX parts and headers as the deprecated ones and
  release temporary images the same way; error paths (non-stream, read-only stream, foreign engine).
- `Kernel\PortAliasValidityKernelTest`: `lint:container` passes for a host on the new port only, the deprecated port
  only, both, and a decorator of the new port; `DocxResponseFactory` gets the host service of the new port.
- `Kernel\DddHostKernelTest`: a DDD host adapter renders through the framework-free ports.

### Changed

- `toFlysystem()` resolves the Flysystem adapter inside its `try`/`finally` (audit MW-W-L1): a missing or invalid
  adapter now also deletes the document's temporary images (the `ExportException` is unchanged).
- Docs: `DocxResponseFactory::streamed()` writes the DOCX at send time (temp file, then copied to the output); USAGE
  recommends `binaryFile()` when an export error must become an error response (audit MW-H-L1/L2).
- Demo controller uses `DocxResponseFactory`. `symfony/deprecation-contracts` is now a direct requirement (it was
  already installed through `symfony/dependency-injection`).

## [1.7.1] - 2026-11-11

Target: 1.7.1 (patch).

### Fixed

- **FrankenPHP / Messenger worker without the services resetter:** temp images of documents that are converted but
  never exported are now also deleted after every Messenger message (handled or failed) and on `console.terminate`,
  not only on `kernel.terminate` / `kernel.reset`. A consumer running with `reset_on_message` off no longer
  accumulates temp files.

### Changed

- CI: standalone `igor` job (igor-php worker-state audit, REQ-CS-008). `docs/FRANKENPHP-WORKER-AUDIT.md` re-audited.

## [1.7.0] - 2026-10-28

HtmlToWord: HTML size, image count and data: URI size limits. See [UPGRADING](UPGRADING.md#to-170).

### Security

- **Input size limits (DoS hardening).** The converter rejects HTML above the new `limits.max_html_bytes` (default
  32 MiB, embedded images included) and documents with more `<img>` tags than `images.max_count` (default 200) with an
  `HtmlParseException` before parsing; a `data:` image whose decoded size exceeds `images.data_uri_max_bytes` (default
  10 MiB) is rejected before it is decoded (`ImageResolveException`). Previously one request could decode hundreds of
  large data URIs or download hundreds of remote images.

### Changed

- Demo: the export form (`/`) and the JSON configuration form (`/custom-config`) render through Symfony Form Types (`DemoExportType`, `DemoCustomConfigType`; flat field names unchanged, bootstrap 5 form theme) with `form_start` / `form_row` / child loop / `form_end`; the controller reads the submitted values through `handleRequest`; the demo now requires `symfony/form` (REQ-TWIG-005).
- **Developer tooling (REQ-MAKE-002):** `make release-check` runs the full REQ-MAKE-002 chain in order (ensure-up, co-author and open-PR gates, composer-sync, cs-fix, cs-check, rector-dry, phpstan, igor, coverage-check, demo release-check). New `make check-no-raw-html-form` target (`.scripts/check-no-raw-html-form.sh`, REQ-TWIG-005); fails on raw `<form>` / `<input>` / `<textarea>` / `<select>` in demo templates and runs in the chain after `check-open-prs`. `check-twig-extra` does not apply (no bundle Twig views).

## [1.6.0] - 2026-10-21

Dependency refresh, logged remote image downloads (psr/log), demo timeout hierarchy, open-PR and Igor release gates, demo smoke workflow. See [UPGRADING](UPGRADING.md#to-160).

### Changed

- Dependencies refreshed (Composer and pnpm/npm lock files of the bundle and its demos, campaign 2026-10-19).
- `.php-cs-fixer.dist.php`: `new ParallelConfig(2)` (REQ-CS-001).
- `ImageResolver` logs remote image downloads through an optional PSR-3 logger (autowired): host and size on success, a reason without the URL on failure (REQ-OBS-001); `psr/log` is now a declared requirement and PSR-3 is adopted in `docs/PSR.md`.
- Demo: PHP `max_execution_time` 30 s and FrankenPHP `max_wait_time` 30 s complete the timeout hierarchy above the 10 s remote image timeout, documented in `docs/DEMO-FRANKENPHP.md` (REQ-RUNTIME-001).
- Demo smoke boots the demo in classic mode (a fresh checkout has no `vendor/` yet, which worker mode cannot boot) and requires a final HTTP 200; `release-check` starts with `ensure-up` and runs the new `check-open-prs` and `igor` (REQ-MAKE-002, REQ-CS-008); new `Demo smoke` workflow (tags, weekly, manual) (REQ-TEST-011); the co-author check accepts git worktrees.
- Documentation: wave-1 REQ compliance — README section order (Quick start before Version information), canonical FrankenPHP claim and documentation list order, canonical pull request template, CONTRIBUTING Cursor Agent settings (REQ-IDE-006), tables of contents, DEMO-FRANKENPHP rewritten for `FRANKENPHP_MODE` with development/production start, timeout hierarchy (REQ-RUNTIME-001) and troubleshooting, commented demo `.env.example`, Spec Kit inventory refresh (50/50).

## [1.5.0] - 2026-10-13

### Changed

- Symfony 7 floor raised from `^7.0` to `^7.4` for every `symfony/*` requirement (`^6.4 || ^7.4 || ^8.0`), matching the CI matrix (6.4, 7.4, 8.0, 8.1). Symfony 7.0–7.3 are no longer installable; README and INSTALLATION aligned.

## [1.4.0] - 2026-10-13

### Fixed

- `header.show_page_number` now adds a centered `{PAGE}` field to the header (the key was accepted but ignored).
- `header.different_first_page` / `footer.different_first_page` now give the first page an empty header/footer (Word `titlePg`); the other side is repeated on the first page so it stays unchanged.
- `styles.heading_map` is now applied: `HeadingN` values set the PHPWord title level (e.g. `h1: Heading2`), any other value is used as the Word paragraph style name.
- `export.flysystem_adapter` is now wired: every service id set in `profiles` is exposed to `DocxExporter` through a service locator and used by `toFlysystem()` for documents of that profile (the injected `$flysystem` stays the fallback).

### Changed

- `league/flysystem` moved from `require` to `suggest` (+ `require-dev`); install it explicitly if you use `toFlysystem()`.
- `symfony/yaml` moved from `require-dev` to `require` (the extension loads `services.yaml` with `YamlFileLoader`).
- CI matrix now includes Symfony 6.4 (the composer floor).
- `.githooks/pre-commit` runs `composer cs-check` inside the Docker `php` service first and only falls back to the host when PHP is installed there.
- Removed the stale sample `src/Resources/config/html_to_word.yaml` (pre-rename `html_to_word` root key; use `src/Resources/config/nowo_html_to_word.yaml`).

### Deprecated

- `fonts.fallback`, `fonts.size_unit`, `styles.custom_class_map`, `export.storage` and `export.local_path`: they never had any effect; setting them now triggers a deprecation (see docs/CONFIGURATION.md#deprecated-keys).

## [1.3.0] - 2026-10-13

### Security

- `remote_host_allowlist`: entries are matched against the URL host only (exact host or subdomain; `.example.com` = subdomains only); `example.com.evil.net` and `http://169.254.169.254/?x=example.com` no longer pass. `#` regex entries are now applied to the host, not the full URL.
- Remote image downloads no longer follow redirects, are pinned to a validated IP whose A/AAAA records are all public (private, loopback, link-local/metadata, CGNAT, ULA, IPv4-mapped… are rejected; unresolvable hosts fail closed) and are capped by the new `images.remote_max_bytes` (default 10 MiB). New `images.remote_allow_private_network` (default `false`) for intranet use.
- `<img src>` with any non-http(s)/`data:` scheme (`file://`, `ftp://`, `php://`, `phar://`…) is rejected. Local filesystem paths are only read inside the new `images.local_base_dir` (default `null` = rejected), besides the bundle's own temp files for inlined remote images.

### Fixed

- `Content-Disposition` for DOCX downloads is built with `HeaderUtils::makeDisposition()` (ASCII fallback + `filename*`); quotes, CR/LF and path separators in `export.filename` can no longer break the header.

## [1.2.6] - 2026-10-09

### Dependencies

- Dev lock refreshed: Symfony 7.4.20, PHPStan 2.3.1, `phpstan/phpstan-phpunit` 2.1.1, Rector 2.7.0, PHPUnit 11.5.57, `nowo-tech/phpstan-frankenphp` 1.2.3.
- Demo `symfony8`: Symfony 8.1.8, Twig 3.30.0; regenerated `config/reference.php`.

## [1.2.5] - 2026-10-09

### Dependencies

- `igor-php/igor-php` require-dev constraint bumped to `^0.10.1`; PHPStan group and `nowo-tech/phpstan-frankenphp` Dependabot bumps (tag cut on the Dependabot commits only).

## [1.2.4] - 2026-09-27

### Added

- **REQ-CS-008:** `igor-php/igor-php` (require-dev only), root `igor.json`, Composer/`Makefile` `igor` target, and `release-check` wiring for FrankenPHP worker-state audit.

### Changed

- **Worker safety (Igor):** justified `// @igor-ignore` annotations and/or `ResetInterface` / request-scoped fixes so `make igor` passes on package `src/`.

[1.2.4]: https://github.com/nowo-tech/HtmlToWordBundle/releases/tag/v1.2.4

## [1.2.3] - 2026-09-24

### Fixed

- **Worker mode / temp files (REQ-WORKER-001):** `htw_b64_*` (data URI) and `htw_img_*` (remote) temp images are tracked per document by `Builder\TemporaryImageFiles`. `DocxExporter` deletes the images of the exported document after save; images never exported (or from a failed conversion) are deleted on `kernel.terminate` and on `kernel.reset`, so FrankenPHP workers without kernel reset no longer accumulate files in the temp dir. See [FRANKENPHP-WORKER-AUDIT.md](FRANKENPHP-WORKER-AUDIT.md).
- **Two documents in one request:** building a second document no longer deletes the remote-image temp files of the first one before it is exported (`inlineRemoteImages()` no longer wipes the previous session).

### Added

- `WordDocument::temporaryFiles()` (optional 4th constructor argument); `RemoteHttpImageInliner::beginDocument()` / `endDocument()` / `abortDocument()` / `releaseTemporaryFiles()`; optional `TemporaryImageFiles` on `ImageResolver` and `RemoteHttpImageInliner`.
- Integration tests simulating consecutive requests on the same container without `services_resetter` reset (`WorkerModeTemporaryFilesTest`).

## [1.2.2] - 2026-08-19

### Security

- **CI:** run `composer audit --locked` after dependency install (REQ-SEC / P3).

## [1.2.1] - 2026-08-18

### Changed

- **Demos:** pin `nowo-tech/hot-reload-bundle` to `^1.4` with FrankenPHP Mercure/`hot_reload` (`dev`/`test` only).

[1.2.1]: https://github.com/nowo-tech/HtmlToWordBundle/releases/tag/v1.2.1

## [1.2.0] - 2026-07-29

### Added

- **`images.remote_timeout`** — configurable HTTP(S) download timeout in seconds for remote images (default **10**, minimum **0.1**); documented in [CONFIGURATION.md](CONFIGURATION.md) (REQ-RUNTIME-001).
- **Makefile** — `down-dev`, `demo-smoke`, `test-coverage-100`, `release-check-demos`; Compose V2 preference with V1 fallback; optional monorepo `update-deps` include (REQ-MAKE-007/009/010).
- **FrankenPHP Friendly** — README banner + worker-mode note; demo Symfony 8 supports `FRANKENPHP_MODE` via `.env` / `docker/entrypoint.sh` on PHP **8.5** (REQ-DEMO-010, REQ-DOCS-017/018).
- **`composer.json` `support`** — issues / source / docs URLs (REQ-PKG-004).
- **Docs** — TOC on long docs; SECURITY AI audit record (REQ-SEC-004 Pass conditional / Medium residual for remote images); PHPUnit `SYMFONY_DEPRECATIONS_HELPER=max[direct]=0` (REQ-DOCS-005, REQ-SF-005).
- **Tests** — expanded unit/integration coverage toward a **100%** line gate (`src/Engine` excluded).

### Changed

- **Coverage gate** — minimum line coverage raised from **85%** to **100%** (`composer coverage-check`, README).
- **PHPStan** — `nowo-tech/phpstan-frankenphp` + `ignoreErrors: []` (REQ-CS-005/006).
- **Lockfiles** — bundle and `demo/symfony8` refreshed.

## [1.1.4] - 2026-07-16

### Fixed

- **`BlockTransformersTest`** — do not double `final` `InlineComposer`; embed a real 1×1 PNG so PhpWord accepts the resolved image path (CI PHPUnit errors).

## [1.1.3] - 2026-07-16

### Added

- **Code of Conduct** — `CODE_OF_CONDUCT.md` (Contributor Covenant) linked from README and CONTRIBUTING.
- **REQ-GIT-001** — no Cursor co-author trailers: `.githooks/commit-msg`, `.scripts/check-no-cursor-coauthor.sh`, CI `git-hygiene` job, and `docs/GITHUB_CI.md`.
- **`tests/Unit/Transformer/BlockTransformersTest.php`** — unit coverage for block transformers; PHPUnit source excludes `src/Engine` from aggregate Clover (engines covered in Integration).

### Changed

- **Coverage clover** — `composer test-coverage` / `coverage-check` write `coverage.xml` at the repo root (was `coverage/clover.xml`).
- **Demo aggregate** — `make up` / `release-verify` / `release-check` target `demo/symfony8` (`up8` / `release-verify8` / `release-check8` remain aliases).

### Removed

- **Demo Symfony 7** — `demo/symfony7` removed; the FrankenPHP demo is only `demo/symfony8`.

## [1.1.2] - 2026-07-03

### Added

- **CodeRabbit** — `.coderabbit.yaml` and `.github/workflows/coderabbit.yml` for automated PR reviews (maintainers; no runtime impact on the bundle).

### Changed

- **Lockfiles** — bundle and `demo/symfony7` `composer.lock` refreshed (`make update-deps`; Symfony 7.4.14, PHPStan, Rector, and related dev tooling).

### Fixed

- **`make update-deps` (demos)** — `demo/symfony7` and `demo/symfony8` Makefiles now define `COMPOSE` and `SERVICE_PHP` before including the shared `Makefile.demo-update-deps.mk`, so `docker-compose run` is invoked instead of failing with `/bin/sh: run: not found`.

## [1.1.1] - 2026-06-13

### Added

- **`docs/SPEC-DRIVEN-DEVELOPMENT.md`** — spec-driven workflow, user stories, and traceability anchors; ENGRAM cross-links updated.

### Changed

- **CI** — matrix job tests PHP **8.2–8.5** against Symfony **7.4**, **8.0**, and **8.1** (minimum minors per REQ-SF-002); main QA job unchanged (PHPStan, CS-Fixer, PHPUnit).
- **Coverage gate** — minimum line coverage lowered from **93%** to **85%** (`composer coverage-check`, README).
- **`RemoteHttpImageInliner`** — constructor-injected services are `readonly` (Rector; no API or behaviour change).
- **Lockfiles** — bundle and demo apps refreshed (`league/flysystem`, Symfony 7.4.x / 8.1.x in demos).

### Fixed

- **`make update-deps`** — demo aggregator no longer recurses infinitely: `demo/Makefile` defines `DEMOS := symfony7 symfony8` so `update-deps-all` delegates to each demo instead of re-invoking the shared script.
- **Demo / release Makefiles** — unterminated `$(abspath …)` on `include` lines in `demo/`, `demo/symfony7/`, and `demo/symfony8/` (aligned with root `BUNDLE_ROOT` + shared `.scripts` includes); `make release-check` could not enter demos before this fix.

## [1.1.0] - 2026-05-07

### Added

- **`RemoteHttpImageInliner`** — before PhpWord runs, resolves remote `<img src="http(s)://…">` to a **temporary absolute path** (PhpWord-friendly); optional cache per URL in one conversion. Requires `images.resolve_remote` (default `true`).
- **`DocxExporter`** calls `RemoteHttpImageInliner::cleanupInlineSession()` **after** the Word writer `save()` completes so raster bytes are embedded in the DOCX (not before).
- **`ImageStyleHelper::completeEmbeddingStyle()`** — when `getimagesize()` fails, width/height still converted from HTML attributes (CSS px → pt) with sensible defaults.
- **Demo** (`demo/symfony7`, `demo/symfony8`): `DemoHtmlSamples::headerFooterDemoOverlay()`, `/custom-config` pre-filled JSON for `header` / `footer`, block-level sample images, `public/demo/sample.png`.

### Changed

- **`DocxExporter` constructor** — first argument `RemoteHttpImageInliner`, second `?FilesystemOperator $flysystem` (unchanged order after that). **Apps using autowiring:** no change. **Manual `new DocxExporter(...)`** (e.g. tests): pass an inliner instance first — see [UPGRADING.md](UPGRADING.md).
- **`WordDocumentBuilder`** service definition uses explicit `autowire: false` and ordered constructor arguments so `RemoteHttpImageInliner` is injected correctly.

### Fixed

- Word displaying “The picture can’t be displayed…” for remote images when temp files were deleted before PhpWord read them during `save()`.

## [1.0.0] - 2026-05-07

### Added

- Symfony bundle for **HTML → DOCX** conversion using **PHPWord**, with **named YAML profiles**, **HTML5** parsing (**masterminds/html5**), sanitization, **tagged transformers**, and **Symfony exporters** (HTTP stream/binary, local file, optional **Flysystem**).
- `HtmlToWordConverterInterface::convertWithInlineProfile(string $html, array $profileConfig): WordDocument` — converts using a **full profile-shaped configuration array** with **no YAML merge** (e.g. JSON loaded from a database). Same structure as one profile under `nowo_html_to_word.profiles`.
- Compatibility with Symfony **6.4**, **7.x**, and **8.x** (see `composer.json`).

### Changed

- **BC:** Symfony configuration root key is **`nowo_html_to_word`** (was `html_to_word`). Rename `config/packages/html_to_word.yaml` → `nowo_html_to_word.yaml` and parameters `%html_to_word.*%` → `%nowo_html_to_word.*%`. DI tags `html_to_word.transformer` / `html_to_word.engine` are unchanged.

[Unreleased]: https://github.com/nowo-tech/HtmlToWordBundle/compare/v1.8.1...HEAD
[1.8.1]: https://github.com/nowo-tech/HtmlToWordBundle/compare/v1.8.0...v1.8.1
[1.8.0]: https://github.com/nowo-tech/HtmlToWordBundle/compare/v1.7.1...v1.8.0
[1.7.1]: https://github.com/nowo-tech/HtmlToWordBundle/compare/v1.7.0...v1.7.1
[1.7.0]: https://github.com/nowo-tech/HtmlToWordBundle/compare/v1.6.0...v1.7.0
[1.6.0]: https://github.com/nowo-tech/HtmlToWordBundle/compare/v1.5.0...v1.6.0
[1.5.0]: https://github.com/nowo-tech/HtmlToWordBundle/compare/v1.4.0...v1.5.0
[1.4.0]: https://github.com/nowo-tech/HtmlToWordBundle/compare/v1.3.0...v1.4.0
[1.3.0]: https://github.com/nowo-tech/HtmlToWordBundle/compare/v1.2.6...v1.3.0
[1.2.6]: https://github.com/nowo-tech/HtmlToWordBundle/compare/v1.2.5...v1.2.6
[1.2.5]: https://github.com/nowo-tech/HtmlToWordBundle/compare/v1.2.4...v1.2.5
[1.2.4]: https://github.com/nowo-tech/HtmlToWordBundle/compare/v1.2.3...v1.2.4
[1.2.3]: https://github.com/nowo-tech/HtmlToWordBundle/compare/v1.2.2...v1.2.3
[1.2.2]: https://github.com/nowo-tech/HtmlToWordBundle/compare/v1.2.1...v1.2.2
[1.2.1]: https://github.com/nowo-tech/HtmlToWordBundle/releases/tag/v1.2.1
[1.2.0]: https://github.com/nowo-tech/HtmlToWordBundle/compare/v1.1.4...v1.2.0
[1.1.4]: https://github.com/nowo-tech/HtmlToWordBundle/compare/v1.1.3...v1.1.4
[1.1.3]: https://github.com/nowo-tech/HtmlToWordBundle/compare/v1.1.2...v1.1.3
[1.1.2]: https://github.com/nowo-tech/HtmlToWordBundle/compare/v1.1.1...v1.1.2
[1.1.1]: https://github.com/nowo-tech/HtmlToWordBundle/compare/v1.1.0...v1.1.1
[1.1.0]: https://github.com/nowo-tech/HtmlToWordBundle/releases/tag/v1.1.0
[1.0.0]: https://github.com/nowo-tech/HtmlToWordBundle/releases/tag/v1.0.0
