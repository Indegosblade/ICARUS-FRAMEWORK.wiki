# CLI Reference

## icarus build

```bash
# Windows application
icarus build --source "C:\Program Files\MyApp" --output intel.db --parser windows

# Linux filesystem
icarus build --source /usr --output linux.db --parser linux

# Resume interrupted build
icarus build -s /path/to/data -o intel.db --parser linux

# Raw output (no sanitization)
icarus build -s /path/to/data -o raw.db --parser windows --skip-hygeia
```

| Flag | Short | Description |
|------|-------|-------------|
| `--source` | `-s` | Path to data source (required) |
| `--output` | `-o` | Output database path (required) |
| `--parser` | `-p` | Parser: `windows`, `linux`, or custom (default: `windows`) |
| `--fresh` | | Ignore checkpoints, rebuild from scratch |
| `--skip-hygeia` | | Skip HYGEIA sanitization. Output will contain raw unsanitized data. Logs `hygeia_skipped=true` to database metadata and prints a loud warning. |

Supports checkpoint/resume — re-run the same command to continue an interrupted build.

---

## icarus query

```bash
icarus query intel.db --stats
icarus query intel.db --search "config"
icarus query intel.db --search "sandbox" --table daemons
icarus query intel.db --sql "SELECT label FROM daemons WHERE sandbox_profile IS NULL"
```

| Flag | Description |
|------|-------------|
| `database` | Path to ICARUS database (positional, required) |
| `--stats` | Table row counts |
| `--search` | FTS5 full-text search |
| `--table` | FTS table (default: `files`, also: `daemons`) |
| `--sql` | Raw SQL query |

---

## icarus diff

```bash
icarus diff old.db new.db
icarus diff old.db new.db --output report.md
```

| Flag | Short | Description |
|------|-------|-------------|
| `old` | | Older database (positional) |
| `new` | | Newer database (positional) |
| `--output` | `-o` | Write report to file (default: stdout) |

The diff report includes all five categories: additions, deletions, property changes, structural changes, and (reserved) resolution changes.
