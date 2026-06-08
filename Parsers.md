# Parsers

ICARUS ships with Windows and Linux parsers. Write custom parsers for any platform.

## Built-In Parsers

| Parser | Name | What It Parses |
|--------|------|---------------|
| **Windows** | `windows` | Windows application directories — PE binaries (EXE/DLL), architecture detection (x86/x64/arm64), DLL cataloguing. Safe `os.walk` traversal handles broken symlinks and inaccessible paths. |
| **Linux** | `linux` | Linux filesystem trees — ELF binaries (x86/x86_64/aarch64/arm/riscv), shared libraries (.so), systemd services |

```bash
# Windows
icarus build --source "C:\Program Files\MyApp" --output app.db --parser windows

# Linux
icarus build --source /usr --output linux.db --parser linux
```

## Writing a Custom Parser

Subclass `BaseParser` and implement four methods:

```python
from icarus.parsers.base import BaseParser
from pathlib import Path
import sqlite3
from typing import Any, Dict

class LinuxParser(BaseParser):

    @property
    def name(self) -> str:
        return "linux"

    @property
    def description(self) -> str:
        return "Linux rootfs or application directory"

    def identify(self, source: Path) -> bool:
        """Return True if this parser handles this source."""
        return (source / "etc").is_dir()

    def get_required_tools(self) -> list:
        return []

    def extract_entities(self, source: Path, db_path: Path) -> Dict[str, Any]:
        """Walk the source, extract entities into the database."""
        import os
        conn = sqlite3.connect(str(db_path))
        count = 0
        try:
            for dirpath, _dirs, filenames in os.walk(source, onerror=lambda e: None):
                for fname in filenames:
                    f = Path(dirpath) / fname
                    try:
                        rel = "/" + str(f.relative_to(source)).replace("\\", "/")
                        conn.execute(
                            "INSERT OR IGNORE INTO files (path, filename, size, file_type) VALUES (?,?,?,?)",
                            (rel, f.name, f.stat().st_size, "other")
                        )
                        count += 1
                    except (PermissionError, OSError):
                        continue
            conn.commit()
        finally:
            conn.close()
        return {"files": count}

    def extract_relationships(self, source: Path, db_path: Path) -> Dict[str, Any]:
        """Map relationships between entities."""
        return {"linked": 0}
```

### Register It

In `icarus/parsers/__init__.py`:

```python
from icarus.parsers.linux import LinuxParser
PARSERS["linux"] = LinuxParser
```

### Use It

```bash
icarus build --source /mnt/rootfs --output linux.db --parser linux
```

## Parser Interface

| Method | Required | Purpose |
|--------|----------|---------|
| `name` | Yes | Parser identifier (used in CLI `--parser` flag) |
| `description` | Yes | Human-readable description |
| `identify(source)` | Yes | Return True if this parser handles the source |
| `get_required_tools()` | Yes | External tools needed (e.g., `["readelf", "aapt"]`) |
| `extract_entities(source, db_path)` | Yes | Main extraction — walk source, populate database |
| `extract_relationships(source, db_path)` | Yes | Map FK relationships between entities |
| `verify(db_path)` | Optional | Quality gates after extraction |
