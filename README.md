# maria-sullivanysn-kit

Count lines, words and characters, with totals.

Small, dependency-free Python utility package generated for day-to-day file chores.
Standard library only — no third-party imports.

## Install

```bash
pip install -e .
```

## Usage

```bash
python -m maria_sullivanysn_kit.cli --help
```

```python
from maria_sullivanysn_kit.core import MariaSullivanysnTool

tool = MariaSullivanysnTool()
print(tool)
```

## Layout

```
maria_sullivanysn_kit/
  __init__.py
  core.py
  cli.py
tests/
  test_core.py
```

## License

MIT © 2026 maria-sullivanysn
