# Parsers

ICARUS ships with an iOS parser. Write custom parsers for any platform.

## Built-In: iOS Parser

Walks an iOS rootfs and populates all schema tables: files, binaries (Mach-O), daemons (launchd plists), entitlements, kexts, and frameworks.

## Writing a Custom Parser

Subclass `BaseParser`:

```python
from icarus.parsers.base import BaseParser
from pathlib import Path
import sqlite3

class LinuxParser(BaseParser):
    name = "linux"

    def parse(self, source: Path, conn: sqlite3.Connection):
        for f in source.rglob("*"):
            if f.is_file():
                conn.execute(
                    "INSERT INTO files (path, filename, size, file_type) VALUES (?,?,?,?)",
                    (str(f.relative_to(source)), f.name, f.stat().st_size, self.detect_type(f))
                )
        conn.commit()
```

Place it in `icarus/parsers/` and import it in `__init__.py`.

## Usage

```bash
icarus build --source /path/to/rootfs --output intel.db --parser linux
```
