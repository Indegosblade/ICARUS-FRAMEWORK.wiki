# ICARUS

**An ontology framework that maps hidden relationships in structured data.**

Build normalized databases from any structured source, query them with FTS5 full-text search, diff across versions to track what changed, and sanitize output with HYGEIA before sharing.

[![CI](https://github.com/Indegosblade/icarus-framework/actions/workflows/ci.yml/badge.svg)](https://github.com/Indegosblade/icarus-framework/actions/workflows/ci.yml)
![Python 3.10+](https://img.shields.io/badge/python-3.10%2B-3776AB?style=flat&logo=python&logoColor=white)
![Platform](https://img.shields.io/badge/platform-Windows%20%7C%20Linux%20%7C%20macOS-lightgrey?style=flat)
![License: PolyForm NC](https://img.shields.io/badge/license-PolyForm%20NC-orange?style=flat)

---

## Quick Start

```bash
pip install git+https://github.com/Indegosblade/icarus-framework.git

# Build — auto-detects parser, HYGEIA sanitization runs automatically
icarus build --source /path/to/data --output intel.db

# Or specify parser explicitly
icarus build --source /usr --output linux.db --parser linux

# Skip sanitization
icarus build --source /path/to/data --output raw.db --skip-hygeia

# Query
icarus query intel.db --stats
icarus query intel.db --search "backboardd"

# Diff
icarus diff old.db new.db
```

**Dependencies:** [HYGEIA](https://github.com/Indegosblade/HYGEIA) (installed automatically).

---

## What It Does

| Command | Purpose |
|---------|---------|
| `icarus build` | Parse a filesystem into a normalized SQLite database |
| `icarus query` | Full-text search, raw SQL, stats, pre-built intelligence queries |
| `icarus diff` | Compare two databases — five-category diff with structural analysis |

---

## Core Features (v2.0.0)

- **Entity resolution** — Atom/Bag/EventLog pattern: immutable atoms, bag merge/split, append-only audit trail
- **FTS5 blocking index** — candidate generation for entity resolution via tokenized full-text search
- **Observations event layer** — temporal events attached to any ontology entity
- **Two-graph architecture** — ontology graph + event graph, joined by cross-graph queries
- **Multi-platform parsers** — Windows (PE binaries), Linux (ELF binaries, systemd, shared libs), or write your own
- **Real-world validated** — 293,445 entities across real-world data (full user profile + Python 3.12 + Chrome + Ubuntu), zero PII
- **Five-category diffing** — additions, deletions, property changes, structural changes, resolution changes
- **Cell-level provenance** — every entity carries source_version_id, confidence, observed_time, marking
- **HYGEIA integration** — PII sanitization as a built-in pipeline phase
- **FTS5 full-text search** — 3 auto-synced indexes (files, daemons, atoms)
- **Checkpoint/resume** — crash at phase N, resume from phase N
- **Safe traversal** — `os.walk` with error callbacks, `try/finally` connections. Handles broken symlinks and permission errors.
- **Pipeline provenance** — auto-finalizes version records with entity_count + completed_at on every run
- **43 tests** — schema, query, diff, pipeline, HYGEIA, provenance, parsers, entity resolution, observations
- **CI** — GitHub Actions: pytest (3.10/3.12/3.13 x ubuntu/windows/macos), ruff, mypy, bandit

---

## Schema

15 normalized tables, 3 FTS indexes, 3 intelligence views, and cell-level provenance:

- **files** — every file (path, size, sha256, type)
- **binaries** — executable metadata (bundle ID, arch, code signing)
- **daemons** — services and daemons (label, program, registered services, sandbox)
- **entitlements** — per-binary entitlement key-value pairs
- **sandbox_profiles/sandbox_rules** — sandbox operations and filters
- **kexts** — kernel extensions (IOKit classes, user clients)
- **frameworks** — system frameworks (public/private)
- **versions** — ingest run tracking (run_id, parser, timestamps, entity_count — auto-finalized by pipeline)
- **observations** — temporal events on any entity
- **atoms/bags/bag_atoms** — entity resolution (Atom/Bag pattern)
- **resolution_event_log** — append-only audit trail

Pre-built views: `v_sandbox_escape_surface`, `v_kernel_attack_surface`, `v_test_binaries`

---

## Pages

- [[Schema]] — Full table definitions, provenance columns, and relationships
- [[Entity-Resolution]] — Atom/Bag/EventLog pattern, BlockingIndex, observations
- [[CLI-Reference]] — All commands, flags, and examples
- [[Parsers]] — Built-in parsers and writing custom ones
- [[Diffing]] — Five-category cross-version comparison
