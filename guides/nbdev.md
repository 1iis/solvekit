# nbdev on Solveit — Field Manual

> Author Python packages in Solveit notebooks; export with nbdev; never edit generated `.py` files unless you deliberately choose to.

## 0. Mental model

| Thing | Role |
|---|---|
| `META.ipynb` / `DEV.ipynb` | Planning, design, handoff, coordination. Not package source. |
| `CRAFT.ipynb` | Stable context loaded into prompts. Not package source. |
| `nbs/*.ipynb` | Durable literate source notebooks. One notebook per module. |
| `src/pkg/*.py` or `pkg/*.py` | Generated Python artifacts from nbdev export. |
| `pyproject.toml` | Package + nbdev configuration in nbdev3. Older repos may still have `settings.ini`. |

Core rule:

> Write source in notebooks. Generate Python with `nbdev-export`.

## 1. First setup

From the repo root:

```bash
nbdev-new
pip install -e .
```

Or clone an existing nbdev repo, then:

```bash
pip install -e .
```

`pip install -e .` makes imports resolve to your local checkout. This is the normal Solveit + nbdev development mode.

> [!TIP]
> Use editable installs instead of CRAFT import hacks. Then test your package like a real package.

## 2. Source notebook pattern

Create one notebook/dialog per module, usually under `nbs/`.

Example:

```text
nbs/00_core.ipynb      → pkg/core.py
nbs/01_utils.ipynb     → pkg/utils.py
```

At the top of each source notebook:

```python
#| default_exp core
```

Mark exported code cells with Solveit’s `e` key. Solveit inserts the normal nbdev directive:

```python
#| export
```

Then export from the repo root:

```bash
nbdev-export
```

> [!IMPORTANT]
> In an nbdev-enabled repo, Solveit uses `e` as nbdev export-marker UI. It does **not** create its own sibling `{dialog_name}.py` export.

## 3. Daily loop

1. Open a source notebook under `nbs/`.
2. Edit note+code pairs.
3. Press `e` on code cells that should export.
4. Press `s` to save the dialog to disk.
5. In terminal, from repo root:

   ```bash
   nbdev-export
   ```

6. Test in a dialog or terminal.

Use autoreload in development/test dialogs:

```python
%load_ext autoreload
%autoreload 2
```

> [!TIP]
> If behavior looks stale, first run `nbdev-export`, then restart the kernel if needed.

## 4. Literate source style

A source notebook is not a scratchpad. It is the canonical implementation narrative.

Use compact, structured note+code tiles:

```text
Markdown note: intent, contract, invariant, links.
Code cell: one import group, constant group, function, class, or method.
Markdown note: next idea.
Code cell: next small implementation tile.
```

Keep examples and assertions near the code they explain. nbdev tests ordinary notebook cells with `nbdev-test`.

Good source notebooks should answer:

- what this symbol/file does;
- why it exists;
- how to use it;
- what must remain true;
- where related files/dialogs live.

## 5. Commands that matter

```bash
nbdev-help       # list commands
nbdev-new        # initialize an nbdev project
nbdev-export     # export notebooks to Python modules
nbdev-test       # run notebook tests
```

Optional/release-oriented:

```bash
nbdev-docs
nbdev-readme
nbdev-bump-version
nbdev-release-git
nbdev-pypi
```

> [!NOTE]
> nbdev3 uses hyphenated commands: `nbdev-export`, not `nbdev_export`. Older guides/repos may show underscore commands.

## 6. What **not** to run in Solveit

Do **not** run these on Solveit dialogs unless explicitly proven safe for that repo:

```bash
nbdev-clean
nbdev-prepare
nbdev-install-hooks
```

Why:

- `nbdev-clean` can strip Solveit-specific metadata.
- `nbdev-prepare` includes `nbdev-clean`.
- `nbdev-install-hooks` installs Jupyter/git hooks that may auto-clean notebooks.

> [!WARNING]
> Never clean `META`, `CRAFT`, or `DEV` dialogs as if they were ordinary nbdev source notebooks. They contain project memory and Solveit metadata.

Safe default:

```bash
nbdev-export
```

If you need tests:

```bash
nbdev-test
```

## 7. Git workflow

Manual Git workflow is fine.

```bash
git status
git add .
git commit -m "Your message"
git push
```

Before committing:

```bash
nbdev-export
nbdev-test
git status
```

Do not assume Solveit checkpoints run nbdev commands. If you commit manually, you are responsible for export/test.

> [!CAUTION]
> Press `s` in Solveit before checking `git diff` or running export commands. Unsaved dialog edits may not be fully written to disk.

## 8. Imports and `__init__.py``__init__.py`

`nbdev-export` generates module files and usually a minimal `__init__.py`.

It does **not** automatically expose every symbol at package top level.

Prefer explicit imports while developing:

```python
from pkg.core import my_function
```

If you want:

```python
from pkg import my_function
```

then make `__init__.py` export it deliberately, e.g.:

```python
from .core import *
```

## 9. Hiding cells is not unexporting

Solveit’s `h` key hides a cell from AI context only.

It does not affect nbdev export.

To stop code from exporting:

- remove the `#| export` marker;
- unmark with `e` if appropriate;
- delete the cell;
- or comment out the code.

## 10. Troubleshooting

### Export missing a symbol

Check:

- cell has `#| export`;
- notebook has correct `#| default_exp module`;
- `nbdev-export` was run from repo root;
- no duplicate function/class names shadow each other;
- generated `.py` file actually contains the symbol.

### Import sees old code

Try:

```bash
nbdev-export
```

Then restart the kernel, or remove cache:

```bash
rm -rf pkg/__pycache__
```

Then re-test.

### Package import works, top-level import fails

Use direct module import first:

```python
from pkg.module import thing
```

Then fix `__init__.py` only if top-level imports are part of the public API.

### nbdev command not found

```bash
pip install nbdev
```

Ensure nbdev is installed in the same environment Solveit is using.

## 11. Source discipline

Generated `.py` files are outputs.

If generated code is wrong, fix:

1. the source notebook;
2. export markers;
3. `#| default_exp`;
4. nbdev config;
5. then rerun `nbdev-export`.

Do not patch generated files directly unless the project explicitly chooses that exception.

## 12. Minimal recommended Solveit + nbdev loop

```bash
pip install -e .
nbdev-export
nbdev-test
git status
```

In dialogs:

```python
%load_ext autoreload
%autoreload 2
```

That is enough for most package development.
