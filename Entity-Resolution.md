# Entity Resolution

Same entity, different sources. ICARUS resolves them using the **Atom/Bag/EventLog** pattern.

---

## Concepts

| Concept | Description |
|---------|-------------|
| **Atom** | An immutable observation from a single source. Contains entity_type, source_key, and a JSON property bundle. Never modified after creation. |
| **Bag** | A resolved entity group. Contains one or more atoms that represent the same real-world thing. Supports merge and split. |
| **Event Log** | Append-only record of every resolution decision (create, merge, split). Includes reason, confidence, and operator. Never updated or deleted. |
| **Blocking Index** | FTS5-based candidate generator. Tokenizes atom properties and matches via full-text search to find potential duplicates in linear time. |

---

## EntityResolver

```python
from icarus.core.resolver import EntityResolver

with EntityResolver("intel.db") as resolver:
    # Ingest atoms from different sources
    a1 = resolver.ingest_atom(
        version_id=1, entity_type="daemon",
        source_key="nginx_config",
        properties={"name": "nginx", "port": 80}
    )
    a2 = resolver.ingest_atom(
        version_id=2, entity_type="daemon",
        source_key="nginx_binary",
        properties={"name": "nginx", "path": "/usr/sbin/nginx"}
    )

    # Automatic resolution: block by shared keys, cluster, create bags
    stats = resolver.resolve("daemon", blocking_keys=["name"])
    # {'merges': 1, 'atoms_resolved': 2}

    # Manual: create a bag from specific atoms
    bag_id = resolver.create_bag("daemon", [a1, a2], canonical_key="nginx")

    # Merge two bags
    survivor = resolver.merge_bags([bag_id, other_bag_id], reason="confirmed same host")

    # Split: move atoms out of a bag into a new one
    new_bag = resolver.split_bag(bag_id, [a2], reason="different deployment")

    # Find atoms not yet assigned to any bag
    unresolved = resolver.unresolved_atoms("daemon")
```

### Methods

| Method | Returns | Description |
|--------|---------|-------------|
| `ingest_atom(version_id, entity_type, source_key, properties)` | int | Create an immutable atom. Returns atom_id. |
| `create_bag(entity_type, atom_ids, canonical_key=None)` | int | Group atoms into a resolved entity. Returns bag_id. |
| `merge_bags(bag_ids, reason="")` | int | Merge multiple bags. Logs before modifying. Returns surviving bag_id. |
| `split_bag(bag_id, atom_ids_to_remove, reason="")` | int | Move atoms to a new bag. Returns new bag_id. |
| `resolve(entity_type, blocking_keys, threshold=0.8)` | dict | Full automated resolution: block, cluster, merge. |
| `unresolved_atoms(entity_type)` | list[int] | Atoms not assigned to any bag. |

---

## BlockingIndex

Generates candidate pairs for entity resolution without O(n^2) comparison.

```python
from icarus.core.resolver import BlockingIndex

with BlockingIndex("intel.db") as idx:
    # Find potential matches for an atom
    candidates = idx.candidates_for(atom_id=1, limit=100)
    # [(2, 0.85), (5, 0.72)] — (atom_id, relevance_score)

    # Never returns self-matches
    # Ranked by FTS5 relevance

    # Manually index an atom (normally handled by triggers)
    idx.index_atom(atom_id=3, entity_type="daemon",
                   source_key="redis", properties={"port": 6379})

    # Rebuild full index from atoms table
    count = idx.rebuild()
```

The blocking index uses FTS5 tokenization: it extracts searchable tokens from atom `source_key` and `properties`, then matches via `MATCH` queries. Tokens shorter than 2 characters are discarded. Up to 10 tokens per atom.

Auto-sync triggers on the `atoms` table keep `atoms_fts` current on insert/delete.

---

## Observations

Track temporal events against any entity in the ontology.

```python
from icarus.core.query import IcarusQuery

with IcarusQuery("intel.db") as q:
    # All observations for a daemon
    q.observations_for("daemons", daemon_id)

    # Time-windowed observations
    q.pattern_of_life("daemons", daemon_id, "2024-01-01", "2024-06-01")

    # When was this entity first observed?
    q.first_seen("files", file_id)

    # Join ontology with observations (cross-graph)
    q.cross_graph_query("daemons", event_type="permission_change")

    # New observations between pipeline runs
    q.observation_diff(start_version_id=1, end_version_id=2)
```

### Observation Queries

| Method | Description |
|--------|-------------|
| `observations_for(entity_table, entity_id)` | All observations for a specific entity |
| `pattern_of_life(entity_table, entity_id, start, end)` | Observations within a time window |
| `first_seen(entity_table, entity_id)` | Earliest observation |
| `cross_graph_query(ontology_table, event_type=None)` | Join ontology entities with their observations |
| `observation_diff(start_version_id, end_version_id)` | New observations between pipeline runs |

---

## Two-Graph Architecture

A single ICARUS database contains two complementary graphs:

- **Ontology graph** — entities (files, binaries, daemons) and their FK relationships. Structural, slow-moving. Answers: *what exists?*
- **Event graph** — observations and resolution decisions. Temporal, fast-moving. Answers: *what happened? when? how?*

Cross-graph queries join them. Example: "which daemons that changed permissions also have new observations in the last run?"

```python
# Join daemons with their permission_change observations
q.cross_graph_query("daemons", event_type="permission_change")
```

---

## Schema Tables

See [[Schema]] for full column definitions:

- `observations` — generic FK to any ontology entity
- `atoms` — immutable property bundles, UNIQUE(source_version_id, entity_type, source_key)
- `bags` — resolved entity groups with atom_count
- `bag_atoms` — atom-to-bag membership (composite PK)
- `resolution_event_log` — append-only audit trail
- `atoms_fts` — FTS5 virtual table, auto-synced via triggers
