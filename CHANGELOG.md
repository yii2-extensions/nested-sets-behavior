# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## 0.2.1 Under development

- docs: align `README.md` with the standard, add Security section and Scorecard, restore skill discovery links, and add skill prompts and contracts.
- ci: update shared workflows to `v2.0.6` and add PHP `8.6` to supported test matrices.
- ci: use shared quality and security defaults and remove redundant local linter configuration and Composer scripts.

## 0.2.0 October 24, 2026

- Bug #85: Update license badge URL in `README.md` and add license header in `LICENSE.md` and kill infection mutant (@terabytesoftw)
- Bug #87: Update `.gitattributes` to exclude additional files from the package, update `LICENSE.md` and add stable version workflows actions (@terabytesoftw)
- Bug #88: Remove unused command coverage options from mutation workflow configuration (@terabytesoftw)
- Bug #89: Update `php-forge/support` version `0.2` in `composer.json` and refactor assertions in test cases (@terabytesoftw)
- Bug #90: Update badge styles and links in `README.md`, reorganize sections for clarity (@terabytesoftw)
- feat!: add transactional tree locking and safe writes; improve integrity, compatibility, tooling, tests, CI, packaging, and documentation.
- fix: add the `Security` and `Quality` workflow badges to `README.md` to match the organization standard.
- docs: update `README.md` to include feature overview images for better visualization,

## 0.1.0 July 8, 2025

- feat: initial development release.
