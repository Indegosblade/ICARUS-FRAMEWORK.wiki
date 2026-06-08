# Diffing

Compare two ICARUS databases to find what changed between versions.

## Five Diff Categories

| Category | What It Catches |
|----------|----------------|
| **ADDITION** | Entity exists in new version, not in old |
| **DELETION** | Entity exists in old version, not in new |
| **PROPERTY_CHANGE** | Same entity, different attribute (e.g., binary hash changed) |
| **STRUCTURAL** | Relationship topology changed — edges moved, not just nodes |
| **RESOLUTION_CHANGE** | Entity resolved differently — atoms re-grouped, bags merged or split |

## CLI

```bash
icarus diff old.db new.db
icarus diff old.db new.db --output report.md
```

## Programmatic API

```python
from icarus.core.differ import IcarusDiffer, DiffCategory

with IcarusDiffer("v1.0.db", "v2.0.db") as d:
    # Full diff — includes structural analysis automatically
    results = d.full_diff()
    
    for name, diff in results.items():
        if diff.total_changes > 0:
            print(f"{name}: {diff.total_changes} changes")

    # Structural changes only
    structural = d.structural_diff()
    for change in structural.structural:
        print(f"  {change['type']}: {change['description']}")

    # Added daemons
    added = d.added_entities(table="daemons", key="label")
    for daemon in added.added:
        print(f"NEW: {daemon['label']}")

    # Changed sandbox profiles
    changed = d.changed_entities(table="daemons", key="label", compare="sandbox_profile")

    # Full Markdown report
    print(d.generate_report())
```

## Structural Diff

Detects relationship topology changes between versions:

- **binary_file_moved** — a binary's parent file changed (different file_id)
- **sandbox_rule_reassigned** — a sandbox rule moved to a different profile
- **entitlement_reassigned** — an entitlement shifted to a different binary

These are not property changes — the entity still exists, but its relationships changed.

## Entitlement Diff

Track new dangerous entitlements across versions:

```python
results = d.entitlement_diff(dangerous_keys=[
    "debug-permission",
    "admin-override",
    "skip-validation",
])
```

## DiffResult

| Property | Type | Description |
|----------|------|-------------|
| `.added` | list[dict] | Entities in new DB only |
| `.removed` | list[dict] | Entities in old DB only |
| `.changed` | list[dict] | Entities with different values |
| `.structural` | list[dict] | Relationship topology changes |
| `.category` | DiffCategory | Classification of this result |
| `.total_changes` | int | Sum of all changes (added + removed + changed + structural) |
| `.to_markdown()` | str | Formatted Markdown |

---

## Observation Diffing

Compare observation records between two versions of the same database, or between two pipeline runs in the same database:

```python
# Cross-database observation diff (via IcarusDiffer)
with IcarusDiffer("old.db", "new.db") as d:
    obs_diff = d.observation_diff()
    print(f"New observations: {len(obs_diff.added)}")
    print(f"Removed observations: {len(obs_diff.removed)}")

# Same-database observation diff (via IcarusQuery)
with IcarusQuery("intel.db") as q:
    diff = q.observation_diff(start_version_id=1, end_version_id=2)
    for row in diff.as_dicts():
        print(f"  {row['entity_table']}:{row['entity_id']} — {row['event_type']}")
```

The observation diff compares individual records by `(entity_table, entity_id, event_type, observed_at)` — so the same entity observed at different times counts as two distinct observations.
