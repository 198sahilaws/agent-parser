# process_agents_json

A small Python utility that flattens GraphQL-style agents JSON payloads into a combined CSV file.

It accepts one or more JSON files of the shape:

```json
{
  "data": {
    "agents": {
      "nodes": [
        { "id": "...", "name": "...", "...": "..." }
      ]
    }
  }
}
```

…and produces a single CSV where each agent is one row. Nested lists and dicts are serialized into the cell so no information is lost.

## Features

- ✅ Accepts **multiple input JSON files** in one run
- ✅ **UTF-8** input/output by default; optional **UTF-8 BOM** for Excel
- ✅ Drops the GraphQL `__typename` meta-field
- ✅ Flattens lists (joined with `"; "`) and dicts (JSON-serialized)
- ✅ Clear per-file error reporting on stderr
- ✅ Sensible exit codes for scripting / CI

## Requirements

- Python **3.9+** (uses `list[dict]` / `dict[str, Any]` style generics)
- No third-party dependencies — standard library only

## Installation

Just download `process_agents_json.py` into your working directory. No `pip install` needed.

```bash
git clone <your-repo-url>
cd <your-repo>
```

## Usage

```bash
python process_agents_json.py <input.json> [<input2.json> ...] [-o output.csv] [--excel]
```

### Arguments

| Argument | Required | Description |
|---|---|---|
| `inputs` | ✅ | One or more input JSON files containing `data.agents.nodes` |
| `-o` / `--output` |   | Output CSV path (default: `agents_combined.csv`) |
| `--excel` |   | Write CSV with UTF-8 BOM for Excel compatibility |

### Examples

**Single file:**
```bash
python process_agents_json.py agents.json -o agents.csv
```

**Multiple files combined into one CSV:**
```bash
python process_agents_json.py file1.json file2.json file3.json -o combined.csv
```

**Excel-friendly output (UTF-8 BOM):**
```bash
python process_agents_json.py agents.json -o agents.csv --excel
```

**Windows (using the `py` launcher):**
```powershell
py.exe .\process_agents_json.py .\agents.json -o ss-1.csv --excel
```

## Output format

- One row per agent
- Column order = first-seen key order across all input files
- `__typename` is removed
- List values → `"; "`-joined string; dict/list elements inside lists are JSON-serialized
- Dict values → JSON-serialized strings
- Scalar values (`str`, `int`, `bool`, `None`) → written as-is

## Exit codes

| Code | Meaning |
|---|---|
| `0` | Success — CSV written with at least one row |
| `1` | No rows produced (all inputs failed or empty) |
| `2` | Argparse / usage error |

## Project structure

```
.
├── process_agents_json.py   # the script
├── README.md                # this file
└── .gitignore
```

## License

MIT (or your preferred license — update this section as needed).