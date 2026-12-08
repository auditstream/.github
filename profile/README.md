# Auditstream

[![CLI Release][badge-release]][link-release]
[![Spec Release][badge-spec]][link-spec]
[![SonarCloud][badge-sonar]][link-sonar]
[![MIT License][badge-license]][link-license]

**Open-source database audit trail engine written in Rust. Zero daemons, pooler-safe actors, and tamper-resistant diffs.**

Auditstream records **who** changed **what** at the database level with full `before` and `after` values, stored in a partitioned append-only history table (`auditstream.changes`) inside your own database and exported on demand using a commit-safe `xid8` cursor.

**No 24/7 consumer daemon. No WAL replication slots. No new infrastructure.**

Single-row `UPDATE` throughput on PostgreSQL 19: hidden by the disk when commits wait for it, `−73%` when the CPU is the limit · `4.5M` PgBouncer transactions, `0` failed, `0` actor leaks · [Benchmarks](https://auditstream.dev/docs/benchmarks/)

→ **[auditstream.dev](https://auditstream.dev)** · **[Docs](https://auditstream.dev/docs/)** · **[Quickstart](https://auditstream.dev/docs/getting-started/)** · **[TypeScript SDK](https://auditstream.dev/docs/typescript/)** · **[Benchmarks](https://auditstream.dev/docs/benchmarks/)** · **[Specification](https://auditstream.dev/docs/wire-format/)**

---

## How it works

1. **Thin adapters attach the actor:** `@auditstream/node`, `@auditstream/prisma` (Prisma 7.1+), and `@auditstream/drizzle` (0.45 & 1.x) propagate identity via `AsyncLocalStorage.run()` and append an unpadded base64url `sqlcommenter` tag (`/*auditstream='...'*/`) — supporting humans, API keys, services, and AI agents acting `onBehalfOf` a user.
2. **Database triggers capture atomically:** Generated `SECURITY DEFINER` triggers write `before`, `after`, `changed`, and actor metadata into `auditstream.changes` (statement-level for `INSERT`/`DELETE`, row-level with `IS DISTINCT FROM` for `UPDATE`). Application roles receive `SELECT` only.
3. **One Rust CLI inspects and exports:** `auditstream init`, `verify`, `status`, `history`, and `export` (JSON Lines & CSV) read committed windows via `xact_id < pg_snapshot_xmin()` so concurrent out-of-order commits are never skipped.

---

## Support status

| Target | Status | Details |
| :--- | :--- | :--- |
| **PostgreSQL** | **Supported & tested** | PostgreSQL 15–19 (verified 15.20–19.0), PgBouncer 1.26, Neon, and Supabase |
| **MySQL** | [Waiting for demand](https://auditstream.dev/docs/roadmap/#waiting-for-demand) | Not supported yet — PostgreSQL is the only supported database |
| **TypeScript SDK** | **Supported** | `@auditstream/*` for Prisma 7, Drizzle, Next.js 16, Hono, and Express |
| **Python SDK** | Planned | No native SDK yet — works today via [`psycopg` and SQL comments](https://auditstream.dev/docs/python/) |
| **Plain SQL** | **Supported** | Any language or driver (Go, Ruby, Java, `psql`) via [SQL comments or `set_config`](https://auditstream.dev/docs/plain-sql/) |

---

## Repositories

| Repository | Description |
| :--- | :--- |
| [`auditstream/auditstream`](https://github.com/auditstream/auditstream) | Rust engine & CLI, normative `spec/`, conformance fixtures, handbook |
| [`auditstream/auditstream-js`](https://github.com/auditstream/auditstream-js) | TypeScript SDKs: [`@auditstream/node`](https://www.npmjs.com/package/@auditstream/node), [`@auditstream/prisma`](https://www.npmjs.com/package/@auditstream/prisma), [`@auditstream/drizzle`](https://www.npmjs.com/package/@auditstream/drizzle) |
| [`auditstream/site`](https://github.com/auditstream/site) | Documentation & site ([auditstream.dev](https://auditstream.dev)) |
| [`auditstream/auditstream-lab`](https://github.com/auditstream/auditstream-lab) | Integrated tests of the published CLI and SDK against real PostgreSQL and PgBouncer |
| [`auditstream/homebrew-tap`](https://github.com/auditstream/homebrew-tap) | Official Homebrew formula (`brew install auditstream/tap/auditstream`) |

---

## Quick install

Versions: [CLI releases](https://github.com/auditstream/auditstream/releases) · [TypeScript SDK releases](https://github.com/auditstream/auditstream-js/releases) · [compatibility](https://github.com/auditstream/auditstream/blob/main/docs/handbook/releases.md#cross-repository-compatibility)

```sh
# Shell (macOS & Linux)
curl --proto '=https' --tlsv1.2 -LsSf https://github.com/auditstream/auditstream/releases/latest/download/auditstream-installer.sh | sh

# Homebrew (macOS & Linux)
brew install auditstream/tap/auditstream

# npm
npm i -g auditstream

# Docker (multi-arch linux/amd64 + linux/arm64)
docker run --rm ghcr.io/auditstream/auditstream:latest --version

# TypeScript SDKs (or replace @auditstream/prisma with @auditstream/drizzle)
pnpm add @auditstream/node @auditstream/prisma
```

**Windows (PowerShell):** `powershell -ExecutionPolicy Bypass -c "irm https://github.com/auditstream/auditstream/releases/latest/download/auditstream-installer.ps1 | iex"`

---

## Community

- **Questions:** [GitHub Discussions](https://github.com/auditstream/auditstream/discussions) · [SUPPORT.md](https://github.com/auditstream/auditstream/blob/main/SUPPORT.md)
- **Chat:** [Auditstream Discord](https://auditstream.dev/discord)

---

## License & Security

- **License:** [MIT License](https://github.com/auditstream/auditstream/blob/main/LICENSE)
- **Security disclosures:** `security@auditstream.dev` · [SECURITY.md](https://github.com/auditstream/auditstream/security/policy)
- **Supply chain:** [SLSA Build Attestations](https://github.com/auditstream/auditstream/attestations) · [GHCR container image](https://github.com/auditstream/auditstream/pkgs/container/auditstream)

[badge-release]: https://img.shields.io/github/v/release/auditstream/auditstream?filter=auditstream-*&style=flat&label=release
[link-release]: https://github.com/auditstream/auditstream/releases/latest
[badge-spec]: https://img.shields.io/github/v/release/auditstream/auditstream?filter=spec-*&style=flat&label=spec&color=2f6fed
[link-spec]: https://github.com/auditstream/auditstream/blob/main/spec/README.md
[badge-sonar]: https://img.shields.io/sonar/quality_gate/auditstream_auditstream?server=https%3A%2F%2Fsonarcloud.io&style=flat&label=SonarCloud
[link-sonar]: https://sonarcloud.io/project/overview?id=auditstream_auditstream
[badge-license]: https://img.shields.io/github/license/auditstream/auditstream?style=flat
[link-license]: https://github.com/auditstream/auditstream/blob/main/LICENSE
