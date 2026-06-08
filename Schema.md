# Schema

ICARUS uses a normalized relational SQLite schema (v4) with FTS5 full-text search indexes, cell-level provenance, and entity resolution infrastructure.

## Entity Tables

All entity tables carry four provenance columns:

| Column | Type | Description |
|--------|------|-------------|
| `source_version_id` | INTEGER | FK to `versions` — which ingest run produced this row |
| `confidence` | REAL | 0.0–1.0, parser certainty (default: 1.0) |
| `observed_time` | TEXT | ISO 8601 timestamp of observation |
| `marking` | TEXT | Access classification: UNCLASSIFIED, PII, SENSITIVE, REDACTED |

Marking lifecycle: UNCLASSIFIED → PII (scanner flags) → REDACTED (HYGEIA sanitizes)

---

### files

| Column | Type | Notes |
|--------|------|-------|
| path | TEXT | Relative path (unique) |
| filename | TEXT | Basename (NOT NULL) |
| extension | TEXT | File extension |
| size | INTEGER | Bytes |
| permissions | TEXT | Unix permissions string |
| sha256 | TEXT | Content hash |
| file_type | TEXT | binary, config, dylib, resource, etc. |

### binaries

| Column | Type | Notes |
|--------|------|-------|
| file_id | INTEGER | FK to files |
| bundle_id | TEXT | Bundle identifier |
| executable_name | TEXT | Binary name |
| arch | TEXT | x86, x64, arm64, unknown |
| code_sign_flags | TEXT | Signing flags |
| team_id | TEXT | Team identifier |
| linked_dylibs | TEXT | JSON array |
| has_restrict | INTEGER | __RESTRICT segment |

### daemons

| Column | Type | Notes |
|--------|------|-------|
| label | TEXT | Service label (unique) |
| plist_path | TEXT | Path to plist (NOT NULL) |
| program | TEXT | Binary path |
| sandbox_profile | TEXT | Sandbox profile name |
| mach_services | TEXT | JSON: advertised Mach services |
| binary_id | INTEGER | FK to binaries |
| run_at_load | INTEGER | Auto-start |

### entitlements

| Column | Type | Notes |
|--------|------|-------|
| binary_id | INTEGER | FK to binaries (NOT NULL) |
| key | TEXT | Entitlement key |
| value | TEXT | Entitlement value |

### sandbox_profiles

| Column | Type | Notes |
|--------|------|-------|
| name | TEXT | Profile name (unique) |

### sandbox_rules

| Column | Type | Notes |
|--------|------|-------|
| profile_id | INTEGER | FK to sandbox_profiles (NOT NULL) |
| operation | TEXT | Operation (NOT NULL) |
| action | TEXT | allow/deny (NOT NULL) |
| filter | TEXT | Filter expression |

### kexts

| Column | Type | Notes |
|--------|------|-------|
| bundle_id | TEXT | Kext bundle ID (unique) |
| iokit_classes | TEXT | JSON array |
| has_user_client | INTEGER | Exposes UserClient |
| personalities | TEXT | JSON: IOKit personalities |

### frameworks

| Column | Type | Notes |
|--------|------|-------|
| name | TEXT | Framework name |
| path | TEXT | Full path (unique) |
| is_private | INTEGER | PrivateFrameworks/ |
| exported_symbols_count | INTEGER | Symbol count |

---

## Infrastructure Tables

### metadata

| Column | Type | Notes |
|--------|------|-------|
| key | TEXT | Setting name (PRIMARY KEY) |
| value | TEXT | Setting value (NOT NULL) |

Standard keys: `schema_version`, `hygeia_skipped`, `hygeia_warning`

### versions

| Column | Type | Notes |
|--------|------|-------|
| id | INTEGER | Auto-increment primary key |
| run_id | TEXT | UUID for each pipeline run (unique) |
| parser_name | TEXT | Parser used |
| source_path | TEXT | Source directory |
| started_at | TEXT | ISO 8601 start time (set at pipeline start) |
| completed_at | TEXT | ISO 8601 completion time (auto-finalized by pipeline) |
| entity_count | INTEGER | Entities extracted (auto-finalized — summed from ingest stats) |

---

## Event Layer

### observations

| Column | Type | Notes |
|--------|------|-------|
| entity_table | TEXT | Target table name (e.g., "daemons", "files") |
| entity_id | INTEGER | FK to the entity's ID in the target table |
| observed_at | TEXT | ISO 8601 timestamp |
| observer | TEXT | What/who recorded this observation |
| event_type | TEXT | Event classification |
| properties | TEXT | JSON payload |
| version_id | INTEGER | FK to versions |
| confidence | REAL | 0.0–1.0 |

Generic FK pattern — any ontology entity can have observations without schema changes.

---

## Entity Resolution (Atom/Bag/EventLog)

### atoms

| Column | Type | Notes |
|--------|------|-------|
| source_version_id | INTEGER | FK to versions (NOT NULL) |
| entity_type | TEXT | Entity classification |
| source_key | TEXT | Source-specific identifier |
| properties | TEXT | JSON property bundle (NOT NULL) |
| created_at | TEXT | ISO 8601 |

Constraint: `UNIQUE(source_version_id, entity_type, source_key)`. Immutable — never updated after creation.

### bags

| Column | Type | Notes |
|--------|------|-------|
| entity_type | TEXT | Entity classification |
| canonical_key | TEXT | Resolved display name |
| created_at | TEXT | ISO 8601 |
| resolved_at | TEXT | When last merge/split occurred |
| atom_count | INTEGER | Number of atoms in this bag |

### bag_atoms

| Column | Type | Notes |
|--------|------|-------|
| bag_id | INTEGER | FK to bags |
| atom_id | INTEGER | FK to atoms |

Composite primary key: `(bag_id, atom_id)`.

### resolution_event_log

| Column | Type | Notes |
|--------|------|-------|
| event_type | TEXT | create, merge, split |
| bag_id | INTEGER | FK to bags |
| atom_ids | TEXT | JSON array of atom IDs involved |
| reason | TEXT | Why this decision was made |
| confidence | REAL | 0.0–1.0 |
| operator | TEXT | "auto" or manual identifier |
| timestamp | TEXT | ISO 8601 |

Append-only — never updated or deleted. Full audit trail.

---

## FTS5 Search

Three FTS5 virtual tables, auto-synced via triggers on INSERT/UPDATE/DELETE:

- **files_fts** — indexes `path`, `filename`, `file_type`
- **daemons_fts** — indexes `label`, `program`, `mach_services`, `sandbox_profile`
- **atoms_fts** — indexes `entity_type`, `source_key`, `properties`

---

## Pre-Built Views

| View | Purpose |
|------|---------|
| `v_sandbox_escape_surface` | Daemons with no-sandbox + mach services |
| `v_kernel_attack_surface` | Kexts with UserClients |
| `v_test_binaries` | Debug/test artifacts in production |

---

## Schema Version

Current: **4** (v2.0.0)

Migration chain:
- v2 → v3: adds `versions` table and provenance columns to all entity tables
- v3 → v4: adds `observations`, `atoms`, `bags`, `bag_atoms`, `resolution_event_log` tables + indexes + `atoms_fts` + triggers

Handled automatically by `initialize_database()`.
