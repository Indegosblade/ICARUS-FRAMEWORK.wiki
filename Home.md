# ICARUS

**Modular intelligence framework for structured data analysis.**

Build normalized databases from filesystem sources, query them with FTS5 full-text search, and diff across versions to track what changed.

**Author:** [@Indegosblade](https://github.com/Indegosblade)

---

## Quick Start

```bash
git clone https://github.com/Indegosblade/icarus-framework.git
cd icarus-framework
pip install .

icarus build --source /path/to/rootfs --output intel.db
icarus query intel.db --stats
icarus query intel.db --search "backboardd"
icarus diff old.db new.db
```

Python 3.9+. Zero pip dependencies.

---

## What It Does

| Command | Purpose |
|---------|---------|
| `icarus build` | Parse a filesystem into a normalized SQLite database |
| `icarus query` | Full-text search, raw SQL, stats, pre-built intelligence queries |
| `icarus diff` | Compare two databases -- find added, removed, changed entities |

---

## Schema

Normalized relational model with 8 entity tables and FTS5 search:

- **files** -- Every file in the filesystem (path, size, permissions, type, sha256)
- **binaries** -- Mach-O/ELF metadata (bundle ID, arch, code signing, linked dylibs)
- **daemons** -- Launch daemons/agents (label, program, mach services, sandbox profile)
- **entitlements** -- Per-binary entitlement key-value pairs
- **sandbox_profiles** -- Sandbox rules (operations, filters, network/mach-lookup access)
- **kexts** -- Kernel extensions (IOKit classes, user clients, dependencies)
- **frameworks** -- System frameworks (public/private, exported symbol counts)

Pre-built views: `v_sandbox_escape_surface`, `v_kernel_attack_surface`, `v_test_binaries`

---

## Pages

- [[Schema]] -- Full table definitions and relationships
- [[CLI-Reference]] -- All commands, flags, and examples
- [[Parsers]] -- Writing custom parsers for non-iOS sources
- [[Diffing]] -- Cross-version comparison and report generation
