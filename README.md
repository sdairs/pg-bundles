# postgres-binaries

Relocatable PostgreSQL + [`pg_clickhouse`](https://github.com/ClickHouse/pg_clickhouse)
tarballs so [`clickhousectl`](https://github.com/ClickHouse/clickhousectl) can run local
PostgreSQL without Docker.

```bash
tar -xzf pg-19.0-pgch-0.11.1-aarch64-apple-darwin.tar.gz
cd pg-19.0-pgch-0.11.1-aarch64-apple-darwin
bin/initdb -D /tmp/pgdata -U postgres --auth=trust
bin/pg_ctl -D /tmp/pgdata -l /tmp/pg.log start
bin/psql -U postgres -c "CREATE EXTENSION pg_clickhouse;"
```

**What this is NOT for:**
- Not production PostgreSQL (untuned, no ICU, musl allocator on Linux).
- Not Developer ID signed or notarized for browser downloads (macOS binaries are ad-hoc
  signed; CLI downloads do not set Gatekeeper quarantine).
- Not a general-purpose PostgreSQL distribution (no headers/PGXS by default; single-arch).

## Consumer contract (`builds.clickhouse.com` & `manifest.json`)

Each release publishes **12 bundles**: PostgreSQL majors **`17`**, **`18`**, and **`19`**
(latest minor of each, pinned in `scripts/versions.env`) across four targets:

| Target | Built in | Runs on |
| --- | --- | --- |
| `aarch64-apple-darwin` | macOS arm64 | macOS 11.0+ |
| `x86_64-apple-darwin` | macOS Intel (`macos-15-intel`) | macOS 10.13+ |
| `aarch64-unknown-linux-musl` | Alpine 3.24 container | Any Linux (glibc or musl), no host shared libs |
| `x86_64-unknown-linux-musl` | Alpine 3.24 container | Any Linux (glibc or musl), no host shared libs |

Canonical unauthenticated URLs (also mirrored as GitHub Release assets):

```text
https://builds.clickhouse.com/postgres-binaries/latest.txt
https://builds.clickhouse.com/postgres-binaries/<tag>/manifest.json
https://builds.clickhouse.com/postgres-binaries/<tag>/<file>
```

Each `<tag>/` prefix is immutable and CDN-cached. `latest.txt` is uploaded last with
`Cache-Control: no-cache` and only advances forward; clients should append a cache-busting
query string (`?t=<nonce>`) when fetching `latest.txt`.

`manifest.json` (`schema: 1`, generated and validated by `scripts/manifest.py`):

```json
{
  "schema": 1,
  "release": "2026.11.28",
  "built_at": "2026-11-28T00:00:00Z",
  "source": { "repo": "ClickHouse/postgres-binaries", "commit": "<sha>" },
  "bundles": [
    {
      "postgres_version": "19.0",
      "postgres_major": "19",
      "extensions": { "pg_clickhouse": "0.11.1" },
      "target": "aarch64-apple-darwin",
      "file": "pg-19.0-pgch-0.11.1-aarch64-apple-darwin.tar.gz",
      "sha256": "<64-hex>",
      "size": 11370169
    }
  ]
}
```

- `file` is relative to the manifest URL, with one entry per `postgres_major` × `target`.
- **Caching:** bundle names omit build revisions, so a dependency bump can reuse a filename
  with different bytes. Always cache by both `file` **and** `sha256`.
- **Verification:** check both the SHA-256 sidecar and GitHub build provenance attestation:

```bash
shasum -a 256 -c pg-19.0-pgch-0.11.1-aarch64-apple-darwin.tar.gz.sha256
gh attestation verify pg-19.0-pgch-0.11.1-aarch64-apple-darwin.tar.gz -R ClickHouse/postgres-binaries
```

## How it works & why

All sources are pinned by version (or commit SHA for `pg_clickhouse` and its ClickHouse
submodules) and SHA-256 in `scripts/versions.env`; `scripts/build.sh` refuses mismatched
downloads and scrubs host/Homebrew compiler and linker variables. Each tarball contains
`bin/`, `lib/`, `lib/postgresql/`, `libexec/` (Linux), `share/postgresql/`,
`share/licenses/`, and `BUNDLE.json`.

- **Linux (`*-unknown-linux-musl`):** built in a digest-pinned Alpine container and ships
  Alpine's musl dynamic loader (`lib/ld-musl-<arch>.so.1`, which is also libc). Because
  ELF `PT_INTERP` cannot be relative, real executables live in `libexec/` and `bin/<name>`
  is a single static launcher (`scripts/launcher.c`, hard-linked under every name) running:
  ```text
  <root>/libexec/ld/<name> --library-path=<root>/lib --preload= --argv0=<root>/bin/<name> -- <root>/libexec/<name> ...
  ```
  `libexec/ld/<name>` is a symlink to `lib/ld-musl-<arch>.so.1` so `pgrep`/`top` show real
  process names; `--argv0=` preserves PostgreSQL's relative lookup of `share/`, `lib/`, and
  sibling binaries; `--preload=` drops host glibc `LD_PRELOAD`. When `SSL_CERT_FILE` and
  `SSL_CERT_DIR` are unset and `/etc/ssl/cert.pem` is absent, the launcher probes standard
  distro CA bundles (RHEL/CentOS/Rocky/Alma/AL2, Fedora p11-kit, openSUSE,
  Debian/Ubuntu/Gentoo/NixOS) and sets `SSL_CERT_FILE`.
  - *Why rejected alternatives failed:* fully static musl breaks `dlopen` (needed for
    PostgreSQL extensions); host-loader musl requires musl on the host and libc detection
    in `chctl`; bundled glibc is not relocatable (NSS/gconv/locale paths are tied to host
    libc); separate `-unknown-linux-gnu` bundles (dropped after `v0.2.0`) doubled the Linux
    matrix without being used since `-musl` runs on glibc hosts too.
- **macOS (`*-apple-darwin`):** built with Xcode CLT, `@rpath` + `@loader_path` relative
  `LC_RPATH`, `minos` 11.0 (`arm64`) / 10.13 (`x86_64`) enforced with
  `-Werror=unguarded-availability-new` across all builds (including OpenSSL), and ad-hoc
  codesigned.
- **Library choices:** OpenSSL (3.5 LTS), `lz4`, and `zstd` are shared in `lib/` because
  many binaries link them (static linking more than doubles tarball size). `libcurl`
  (HTTP/HTTPS only), `libuuid`, `zlib`, `libedit`, and `ncurses` are static on Linux
  (macOS uses OS `zlib`/`libedit`/`libSystem`). `libedit` (BSD) replaces GNU `readline`
  to avoid GPLv3 in `psql`. `--without-icu` keeps bundles small since local dev uses
  C/libc collations.

## Developing & testing locally

```bash
# macOS (Xcode CLT; host arch only — use `arch -x86_64 /bin/bash` for Intel on arm64)
scripts/build.sh
PG_MAJOR=18 scripts/build.sh

# Linux (Docker; runs build.sh inside the pinned Alpine container)
scripts/build-linux.sh                    # Docker host arch, default PG_MAJOR=19
PG_MAJOR=17 scripts/build-linux.sh x86_64

# Self-tests (extract, initdb, start, CREATE EXTENSION pg_clickhouse, dep closure)
scripts/selftest.sh dist/pg-*.tar.gz
scripts/selftest-container.sh centos:7 dist/pg-*-x86_64-unknown-linux-musl.tar.gz
PGB_CONTAINER_USER=root scripts/selftest-container.sh debian:10 dist/pg-*-x86_64-unknown-linux-musl.tar.gz
# scripts/selftest-root.sh <tarball> directly tests root -> unprivileged privilege drop

# Manifest & update checker (Python 3 stdlib only)
scripts/manifest.py generate --release 0000.00.00-dev
scripts/manifest.py validate --release 0000.00.00-dev --check-source
scripts/check-updates.py                  # dry run (reports updates, edits nothing)
scripts/check-updates.py --write          # updates scripts/versions.env
```

**Stamp gotcha:** `.build/<target>/stamps/` tracks completed step names/versions, not
edits to `scripts/build.sh` or `scripts/launcher.c`. Pass `PGB_CLEAN=1` after modifying
build recipes or launcher code (downloaded tarballs in `.build/sources/` are kept).

## Releasing & maintaining

1. **Weekly update PRs:** `.github/workflows/update.yml` runs Mondays at 05:17 UTC (or on
   `workflow_dispatch`, dry-run by default), runs `scripts/check-updates.py --write`,
   force-pushes `auto-update/versions`, opens/updates a PR, and calls `build.yml` via
   `workflow_call` to build and self-test all 12 bundles.
   - `GITHUB_TOKEN` pushes do not trigger `pull_request` workflows, so `workflow_call`
     checks attach to the triggering `main` commit rather than the PR head SHA; if `main`
     requires status checks, close/reopen the PR (or push with a GitHub App token).
   - GitHub disables scheduled workflows after 60 days of repo inactivity; re-enable
     `update` in the Actions tab if needed.
2. **Cutting a release:** review and merge the PR to `main`, then push a UTC CalVer
   annotated tag (`YYYY.MM.DD`):
   ```bash
   TAG=$(date -u +%Y.%m.%d)
   git tag -a "$TAG" -m "$TAG" && git push origin "$TAG"
   ```
   Same-day revisions append `.N` (`2026.11.28.1`); prerelease tags (`2026.11.28-rc1`)
   publish as GitHub prereleases and skip updating `latest.txt`. GitHub Release titles
   summarize the bundled versions (e.g.
   `2026.11.28 — PG 19.0, 18.7, 17.12 + pg_clickhouse 0.11.1`). Re-running a tag workflow
   is idempotent (existing S3 objects are reused; existing GitHub Releases update assets
   with `--clobber` and refresh the title and release notes).
3. **S3 & CDN (`builds.clickhouse.com`):** `upload-builds` and `publish-latest` in
   `.github/workflows/build.yml` run only on `ClickHouse/postgres-binaries` (skipped on
   forks). They assume OIDC role `arn:aws:iam::542516086801:role/external-s3-upload`
   (`ClickHouse/clickhouse-private`, `tests/ci/terraform/external_s3_upload.tf`) targeting
   `s3://clickhouse-builds/postgres-binaries/`. The role needs `s3:ListBucket` scoped to
   `postgres-binaries/*` (so `HeadObject` returns `404`, not `403`, on missing keys), and
   CloudFront must forward query strings for `latest.txt?t=...`.
4. **Manual updates (NOT tracked by `scripts/check-updates.py`):**
   - `libedit` and `ncurses` versions/hashes in `scripts/versions.env`.
   - Pinned Alpine/musl digest in `scripts/build-linux.sh` and `.github/workflows/build.yml`
     (keep `MUSL_VERSION`/`MUSL_SHA256` in `scripts/versions.env` in lockstep).
   - `PG_MAJORS` in `scripts/versions.env` and the `pg` matrix in `.github/workflows/build.yml`.
   - Test container digests in `.github/workflows/build.yml` and the macOS ClickHouse pin
     in `scripts/start-clickhouse-macos.sh`.

## Known limitations & sharp edges

- **macOS Gatekeeper & older OS:** binaries are ad-hoc signed only (browser downloads get
  quarantined). Minimum OS versions (11.0 arm64 / 10.13 x86_64) are enforced at compile
  time and checked via Mach-O load commands, not booted on old macOS in CI.
- **No ICU / no headers:** `--without-icu` disables ICU collations; `include/` and PGXS
  are dropped unless built with `PGB_KEEP_INCLUDE=1` (untested).
- **musl behavior on Linux:** server user lookup reads `/etc/passwd` (no NSS/LDAP;
  arbitrary `docker run --user 1234` fails); collations sort in code-point order; `ps`
  shows the loader command line with shortened process titles (`pgrep`/`top` show real
  names); `libexec/` binaries cannot be executed directly on glibc hosts.
- **Extraction path:** must not contain `:` (musl `--library-path` delimiter) and must not
  sit on a `noexec` mount.
- **Small `/dev/shm` containers:** Docker's default 64 MiB `/dev/shm` can fail parallel
  queries; pass `-c dynamic_shared_memory_type=sysv` (or enlarge `/dev/shm`).
- **Running as root:** PostgreSQL refuses to run as root; drop privileges to an
  unprivileged `/etc/passwd` user with traverse (`o+x`) access to the bundle and ownership
  of the data dir (see `scripts/selftest-root.sh`).
- **Bare containers & TLS:** outbound HTTPS/TLS requires system CA certs (install
  `ca-certificates` or set `SSL_CERT_FILE`).

## License

Build scripts, workflows, and documentation in this repository are licensed under the
[Apache License 2.0](LICENSE). Every bundle includes `share/licenses/postgres-binaries.LICENSE`
alongside third-party licenses for PostgreSQL, `pg_clickhouse`, and all bundled
dependencies under `share/licenses/`.
