# Diffing

Compare two ICARUS databases to find what changed between versions.

## CLI

```bash
icarus diff old.db new.db
icarus diff old.db new.db --output report.md
```

## Programmatic API

```python
from icarus.core.differ import IcarusDiffer

with IcarusDiffer("v26.0.db", "v26.4.db") as d:
    # Added daemons
    added = d.added_entities(table="daemons", key="label")
    for daemon in added.added:
        print(f"NEW: {daemon['label']}")

    # Removed kexts
    removed = d.removed_entities(table="kexts", key="bundle_id")

    # Changed sandbox profiles
    changed = d.changed_entities(table="daemons", key="label", compare="sandbox_profile")

    # Full diff + Markdown report
    print(d.generate_report())
```

## Entitlement Diff

Track new dangerous entitlements across versions:

```python
results = d.entitlement_diff(dangerous_keys=[
    "com.apple.private.security.no-sandbox",
    "task_for_pid-allow",
])
```

## DiffResult

| Property | Type | Description |
|----------|------|-------------|
| `.added` | list[dict] | Entities in new DB only |
| `.removed` | list[dict] | Entities in old DB only |
| `.changed` | list[dict] | Entities with different values |
| `.total_changes` | int | Sum of all changes |
| `.to_markdown()` | str | Formatted Markdown |
