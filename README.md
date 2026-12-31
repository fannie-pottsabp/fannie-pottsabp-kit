# fannie-pottsabp-kit

Sort a folder of files into per-type subfolders.

Small, dependency-free Python utility package generated for day-to-day file chores.
Standard library only — no third-party imports.

## Install

```bash
pip install -e .
```

## Usage

```bash
python -m fannie_pottsabp_kit.cli --help
```

```python
from fannie_pottsabp_kit.core import FanniePottsabpTool

tool = FanniePottsabpTool()
print(tool)
```

## Layout

```
fannie_pottsabp_kit/
  __init__.py
  core.py
  cli.py
tests/
  test_core.py
```

## License

MIT © 2026 fannie-pottsabp
