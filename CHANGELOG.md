# Changelog

All notable changes to Clywell.Core.Audit will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

## [1.0.2] - 2026-06-02

### Changed

- Bumped `Microsoft.Extensions.DependencyInjection.Abstractions` from `10.0.5` to `10.0.8`
- Bumped `Microsoft.EntityFrameworkCore` from `10.0.5` to `10.0.8`
- Bumped `Microsoft.EntityFrameworkCore.Sqlite` from `10.0.5` to `10.0.8` (integration tests)
- Bumped `Microsoft.Extensions.DependencyInjection` from `10.0.5` to `10.0.8` (integration tests)
- Bumped `Microsoft.NET.Test.Sdk` from `18.3.0` to `18.6.0` (tests)
- Bumped `coverlet.collector` from `8.0.0` to `10.0.1` (tests)
- Bumped `Microsoft.SourceLink.GitHub` from `10.0.103` to `10.0.300`

## [1.0.1] - 2026-03-15

### Changed

- `Clywell.Core.Audit.EntityFramework` now targets `Microsoft.EntityFrameworkCore` `10.0.5` (from `10.0.3`)
- integration test dependencies updated to `Microsoft.EntityFrameworkCore.Sqlite` `10.0.5` and `Microsoft.Extensions.DependencyInjection` `10.0.5`
- updated `Microsoft.Extensions.DependencyInjection.Abstractions` to `10.0.5` (from `10.0.3`)

## [1.0.0] - 2026-03-04

### Added

- Initial release of `Clywell.Core.Audit` with audit trail abstractions
- `AuditEntry` and `AuditChange` models
- `IAuditLogger`, `IAuditUserProvider`, `IAuditTimestampProvider` interfaces
- `IAuditService` with default `AuditService` implementation for manual audit logging
- `AuditOptions` with fluent configuration (`AuditOnly<T>()`, `Ignore<T>()`)
- `AddAudit()` DI extension method
- Initial release of `Clywell.Core.Audit.EntityFramework` with EF Core integration
- `AuditSaveChangesInterceptor` for automatic entity change tracking
- Delta-only change tracking (only changed properties recorded for updates)
- `AddAuditEntityFramework()` DI extension method
- `UseAuditInterceptor(IServiceProvider)` DbContext options extension method

[Unreleased]: https://github.com/clywell/clywell-audit/compare/v1.0.2...HEAD
[1.0.2]: https://github.com/clywell/clywell-audit/compare/v1.0.1...v1.0.2
[1.0.1]: https://github.com/clywell/clywell-audit/compare/v1.0.0...v1.0.1
[1.0.0]: https://github.com/clywell/clywell-audit/releases/tag/v1.0.0
