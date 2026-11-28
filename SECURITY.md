# Security Policy

## Reporting a Vulnerability

Please report security vulnerabilities in this repository or its published
PostgreSQL bundles privately via [GitHub Security Advisories](https://github.com/ClickHouse/postgres-binaries/security/advisories/new)
or by emailing `security@clickhouse.com`.

Do not open public GitHub issues for security vulnerabilities.

## Scope

Bundles published by this repository are intended for **local development**
(e.g. `clickhousectl local postgres`), not production deployments. All upstream
sources are pinned by SHA-256 in `scripts/versions.env`, and every released
tarball is published with a SHA-256 checksum and a GitHub build provenance
attestation (`gh attestation verify`).
