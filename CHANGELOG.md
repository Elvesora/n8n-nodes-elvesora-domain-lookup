# Changelog

All notable changes to this project are documented in this file. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and releases follow [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.2.0] - Unreleased

### Changed

- API requests go to https://www.elvesora.com.
- Lookups without `remaining` and `limit` are accepted, because the API no longer returns balances. Simplified output no longer has these two fields.

## 0.1.0 - 2026-08-12 (not published)

### Added

- Elvesora API credential with a non-billable authenticated connection test.
- Company-domain lookup for each incoming n8n item.
- Strict local input and completed-response contract validation.
- Simplified and raw response modes with request-ID tracing.
- Credit-aware error guidance and Continue On Fail output.
- Unit and node-execution tests, CI, provenance publishing, documentation, and example workflow.

### Security

- Reject release tags that are not exact SemVer or do not match the package version.

[Unreleased]: https://github.com/Elvesora/n8n-nodes-elvesora-domain-lookup/compare/0.2.0...HEAD
[0.2.0]: https://github.com/Elvesora/n8n-nodes-elvesora-domain-lookup/releases/tag/0.2.0
