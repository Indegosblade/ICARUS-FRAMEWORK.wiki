# Schema

ICARUS uses a normalized relational SQLite schema with FTS5 full-text search indexes.

## Entity Tables

### files

| Column | Type | Notes |
|--------|------|-------|
| path | TEXT | Full path (unique) |
| filename | TEXT | Basename (NOT NULL) |
| extension | TEXT | File extension |
| size | INTEGER | Bytes |
| permissions | TEXT | Unix permissions string |
| sha256 | TEXT | Content hash |
| file_type | TEXT | Mach-O, plist, text, etc. |

### binaries

| Column | Type | Notes |
|--------|------|-------|
| file_id | INTEGER | FK to files |
| bundle_id | TEXT | Bundle identifier |
| arch | TEXT | arm64e, x86_64, etc. |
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

## FTS5 Search

Two FTS5 virtual tables:

- **files_fts** -- indexes `path`, `filename`, `file_type`
- **daemons_fts** -- indexes `label`, `program`, `mach_services`, `sandbox_profile`

Triggers keep FTS in sync on INSERT/UPDATE/DELETE.

---

## Pre-Built Views

| View | Purpose |
|------|---------|
| `v_sandbox_escape_surface` | Daemons with no-sandbox + mach services |
| `v_kernel_attack_surface` | Kexts with UserClients |
| `v_test_binaries` | Debug/test artifacts in production |
