# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.2.1] - 2026-12-26

### Added
- Tracked `Descriptions of instance set.docx` as the source instance description and linked it from the README document index.

## [1.2.0] - 2026-12-26

### Added
- README sections for U-shaped robotic ALBP, sequence-dependent setup-time variants, and the cost-oriented setup-time variant, including references [2]–[4].
- Explicit folder mapping for `Instances/`, `Instances_with_Low_Setup/`, `Instances_with_High_Setup/`, and `Instances_Cost_RALBP_With_Setup/`.
- Team GitHub repositories link in the README.

### Changed
- Clarified that the U-shaped variant reuses the base instance data and that the cost-oriented variant optimizes cycle time and robot purchasing cost simultaneously.
- Standardized README and reference formatting.

## [1.1.0] - 2026-10-21

### Changed
- Unified the instance file format across the entire dataset:
  - All `<tag>` header labels are now lowercased (e.g., `Precedence relations` -> `precedence relations`).
  - `number of mated-station` and `mated-station number` are consolidated to `number of mated-stations`; `number of stations` is left unchanged.
  - Every file now ends with exactly one `<end>` tag; trailing blank lines are removed while internal blank lines are preserved.
- Precedence relations (both the `i,j` and `i j 1` forms) and the task-time column layouts are intentionally left unchanged to keep downstream parsers compatible.


## [1.0.0] - 2026-10-12

### Added
- Unified project documentation: add CHANGELOG.md (this file) and a single-line VERSION, and append a documentation index to README.
