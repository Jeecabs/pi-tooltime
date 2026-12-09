# Changelog

All notable project changes appear in this file.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/). Version numbers follow [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [1.1.0] - 2026-12-10

### Changed

- Raised the Pi peer floor to 1.2.0. Coaching only applies to user prompts, which relies on the `messageType` field of `before_agent_start`.
- Updated `@earendil-works/pi-coding-agent` development dependency to `^1.9.0` and patched transitive dependency security advisories.

### Fixed

- Tasks cancelled with Escape now record an `aborted` outcome from `agent_settled`, even when no assistant message carried an aborted stop reason.

## [1.0.0] - 2026-08-05

### Added

- Added `off`, `analytics`, and `coach` modes with environment mode authority.
- Added status, report, analyze, findings, prompt preview, mode, and reload commands.
- Added local JSONL Task Traces with exact task, tool-wall, and tool-call timing.
- Added fixed call classifications, fixed Result Kinds, and process-keyed `h1:` Local Fingerprints.
- Added deterministic detectors for repeated calls, full-suite loops, broad searches, slow empty searches, and explicit source-routing mismatches.
- Added bounded baseline and observed Guidance Rules with policy version fields.
- Added the Pi-independent package-root Core v1 interface and compiled declarations.
- Added a strict raw-event task recorder, trace-decoding diagnostics, frozen outputs, audience-explicit formatting, and rejected-trace accounting.
- Added opt-in Remote Export with an explicit smaller trace schema.
- Added project trust handling for project config. Pi Tooltime ignores project Remote Export values.
- Added a unique JSONL writer file for each store instance, including instances that share a session ID.
- Added packed runtime and native TypeScript consumer contract checks.

### Changed

- Replaced the package-root wildcard barrel with five reviewed runtime exports.
- Made finding task aggregation independent of caller-supplied task ID uniqueness.
- Made Core ordering independent of host locale.
- Removed quadratic mutation-barrier scans from finding detection.
- Moved type checking and declaration builds to the locked TypeScript 7 native compiler (`tsgo`).
- Aligned Node declarations and Pi peer metadata with the minimum supported runtime lines.

### Fixed

- Serialized active-file compaction with scheduled appends so compaction cannot discard a concurrent trace.
- Made shell search scope and mutation classification respect quoted, escaped, and ANSI-C-quoted operators.
- Made equal mixed-confidence finding aggregates order independently of trace input order.

### Security

- Added explicit stored and remote allowlists that discard extra trace, call, and finding fields.
- Added fixed policy registries and conservative normalization for unsafe names and unknown actions.
- Added process-random HMAC keys so Local Fingerprints do not correlate across processes.
- Added local `0700` directory modes, `0600` trace modes, no-follow opens, and link checks.
- Added 4 MiB trace-line, 16 MiB active-writer-file, and 32 MiB read-budget limits.
- Added remote rejection for endpoint credentials, query strings, fragments, insecure non-loopback HTTP, and redirect responses.
- Added strict bearer-token character validation and generic redacted request failures.
- Added model-safe grouping for custom tool identifiers in `/tooltime analyze` reports.
- Added protection against file-based remote opt-in from relative or project-contained agent directories.
- Added bounded pending remote requests, timeouts, no retries, and status-only failure reporting.
- Added strict Core lifecycle errors, runtime input bounds, immutable result snapshots, and hostile-input containment.

[Unreleased]: https://github.com/Jeecabs/pi-tooltime/compare/v1.1.0...HEAD
[1.1.0]: https://github.com/Jeecabs/pi-tooltime/releases/tag/v1.1.0
[1.0.0]: https://github.com/Jeecabs/pi-tooltime/releases/tag/v1.0.0
