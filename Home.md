# hifiyaml Wiki

A **high-fidelity WYSIWYG YAML parser and emitter** that preserves exact formatting — comments, anchors, aliases, blank lines, indentation, and inline comments are all kept byte-for-byte.

## Installation

```bash
pip install hifiyaml
```

## Quick Start

```python
import hifiyaml as hy

data = hy.load("config.yaml")                          # load into list[str]
block = hy.get(data, "cost function/geometry")         # extract a block
hy.modify(data, "cost function/geometry", new_block)   # replace a block
hy.drop(data, "cost function/jb evaluation")           # remove a block
hy.dump(data, fpath="config_modified.yaml")            # write to file
```

## Pages

- [YAML Elements](https://github.com/hifiyaml/hifiyaml/wiki/YAML-elements) — YAML syntax elements and how hifiyaml treats them
- [`hifiyaml` Guide](https://github.com/hifiyaml/hifiyaml/wiki/%60hifiyaml%60-guide) — Core concepts: querystr, blocks, comments, and the full API

## Design Principle

Unlike PyYAML or ruamel.yaml, hifiyaml does **not** parse YAML into Python dicts/lists. Instead, it treats a YAML file as a **structured text file** — a `list[str]` where each element is one line. This guarantees:

- **Exact formatting preservation** — what you see in the file is what you get back (WYSIWYG)
- **Minimal diffs** — only changed lines show up in diff
- **Comment preservation** — including leading comments, inline comments, and anchors/aliases

## Links

- [PyPI](https://pypi.org/project/hifiyaml/)
- [Source Code](https://github.com/hifiyaml/hifiyaml)
- [Issue Tracker](https://github.com/hifiyaml/hifiyaml/issues)