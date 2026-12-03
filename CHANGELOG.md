# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added

- Open source release under MIT License (Infynno Solutions)
- Contributing guide, Code of Conduct, security policy, and GitHub issue templates
- CI workflow for web lint and build

### Fixed

- Postman collection import no longer drops requests whose URL starts with a variable such as `{{baseUrl}}`: collection variables are substituted, and a base URL defined only in a Postman environment resolves against the verified host

## [0.1.0] - 2026-05-25

### Added

- Multi-tenant organizations with roles, invitations, and onboarding
- Host verification (DNS + HTTP) and load test management with k6 execution
- Web app: dashboard, hosts, load tests, settings (account, appearance, security, organization)
- FastAPI backend with Celery workers, PostgreSQL, and Redis

[Unreleased]: https://github.com/infynno-solutions/loadwhiz/compare/v0.1.0...HEAD
[0.1.0]: https://github.com/infynno-solutions/loadwhiz/releases/tag/v0.1.0
