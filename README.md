# python-auto-req

Scan your Python project's `.py` and `.ipynb` files, discover every third-party
package that is actually **imported**, and add them to `requirements.txt`.

> **Only packages explicitly referenced in your source files are considered.**
> Packages installed in `.venv` but never imported are ignored.

---

## Features

- Recursively scans `.py` and `.ipynb` files (skips `.venv`, `.git`, `__pycache__`, etc.)
- Uses the active Python environment to resolve module → distribution name + version
- Falls back to a **live PyPI search** for unknown modules with an interactive menu:
  - Pick from top-5 results ranked by n-gram similarity
  - Auto-select top match (`[a]` or `--auto`)
  - Enter a name manually (`[m]`)
  - Skip (`[s]`) or quit (`[q]`)
- Offers to run `pip install -r requirements.txt` after writing

---

## Installation

```bash
pip install python-auto-req
```

Or from source:

```bash
git clone https://github.com/Amit-Roy/python-auto-req
cd python-auto-req
pip install -e .
```

---

## Usage

```bash
# Preview what would be added (dry-run, interactive)
auto-req

# Write requirements.txt
auto-req --dry-run 0

# Write requirements.txt, auto-pick top PyPI match for unknowns
auto-req --dry-run 0 --auto

# Scan a specific directory
auto-req --dir /path/to/project --dry-run 0
```

Or via Python:

```bash
python -m auto_req --dry-run 0
```

### CLI options

| Option | Default | Description |
|---|---|---|
| `--dry-run 0\|1` | `1` | `1` = preview only; `0` = write to file |
| `--auto` | off | Always pick the top PyPI match (no prompts) |
| `--dir DIR` | `.` | Project root to scan |
| `--requirements FILE` | `./requirements.txt` | Path to requirements.txt |

---

## Interactive resolution example

```
  Unrecognised module: 'yfinance'
  Searching PyPI for 'yfinance'... 5 result(s).
  Top PyPI matches:
    [1] yfinance       (similarity 1.00)
    [2] yfinance-cache (similarity 0.78)
    [3] yfinance-ez    (similarity 0.72)
    ...

  [1-5] select a match above
  [a]   auto-select top match for ALL remaining unknowns
  [m]   enter the correct dist name manually
  [s]   skip  (omit from requirements, continue)
  [q]   quit  (stop resolution now)

  Your choice: 1
```

---

## Development

```bash
pip install -e ".[dev]"
pytest
```

---

## Publishing to PyPI

Publishing is handled automatically by GitHub Actions ([.github/workflows/publish.yml](.github/workflows/publish.yml)) whenever you push a version tag.

### One-time PyPI Trusted Publisher setup

1. Go to <https://pypi.org/manage/account/publishing/>
2. Add a **pending publisher** with:
   - **PyPI project name**: `python-auto-req`
   - **GitHub owner**: `Amit-Roy`
   - **Repository name**: `python-auto-req`
   - **Workflow filename**: `publish.yml`
   - **Environment name**: `pypi`
3. On GitHub, create a repository **Environment** named `pypi`  
   *(Settings → Environments → New environment)*

### Releasing a new version

```bash
# 1. Bump the version in pyproject.toml (and src/auto_req/__init__.py)
# 2. Commit and push
git add pyproject.toml src/auto_req/__init__.py
git commit -m "chore: release v0.2.0"
git push

# 3. Tag and push – this triggers the publish workflow
git tag v0.2.0
git push --tags
```

The workflow will:
1. Run the full test matrix
2. Build wheel + sdist
3. Verify the tag matches the package version
4. Publish to PyPI via OIDC (no API token required)

### Local build (optional)

```bash
pip install -e ".[dev]"
python -m build
```

MIT
