# Changelog

All notable changes to this project will be documented in this file.
This project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.0.0] – 2025-08-06

### Added
- Introduce `info.toml` to centralize font metadata (fontform, license,
  published year, foundry, family, summary and designer info).

### Changed
- Rename `readme.markdown` → `README.md` and update the image path to
  `./assets/images/linden-hill-1.jpeg`.
- Rename `Open Font License.markdown` → `LICENSE.txt`; reduce it to the
  core SIL Open Font License v1.1 text.
- Restructure project layout:
  - Remove top-level OTF binaries.
  - Move UFO source files from `source/Linden Hill Italic.ufo/...` to
    `font/LindenHill+Italic.ufo/...`.
  - Consolidate all font data under the new `font/` directory.

### Removed
- Delete `Linden Hill.otf` and `Linden Hill Italic.otf` from the root.
- Remove the legacy `Open Font License FAQ.markdown`.

---

[1.0.0]: https://github.com/REPO_OWNER/PROJECT_NAME/compare/...v1.0.0 (Comparing agaisnt the start of the project)
