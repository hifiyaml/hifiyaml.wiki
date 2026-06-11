# `hifiyaml` Guide

## 1. Core Data Model

`hifiyaml` treats a YAML file as a Python `list[str]` — each element is one line (trailing whitespace stripped). All operations work on this list directly.

```python
import hifiyaml as hy

data = hy.load("config.yaml")   # returns list[str]
# data[0] = "cost function:"
# data[1] = "  cost type: 3D-Var"
# ...
```

---

## 2. Query String (`querystr`)

A `/`-separated path describing how to descend the YAML tree to reach a target block.

```
"cost function/background error/components/1/covariance/members from template"
```

**Rules:**
- Each segment is either a **dictionary key** (matched by `key:` in the line) or a **list index** (an integer, 0-based, counting `- ` entries)
- Leading/trailing `/` are stripped automatically
- Segments are matched sequentially — each narrows the search range

**Example YAML:**
```yaml
variational:
  minimizer:
    algorithm: DRPCG
  iterations:
  - geometry:
      nml_file: ./namelist.atmosphere1
      streams_file: ./streams.atmosphere
      deallocate non-da fields: true
      interpolation type: unstructured
    gradient norm reduction: 1e-3
    ninner: 50
  - geometry:
      nml_file: ./namelist.atmosphere2
      streams_file: ./streams.atmosphere
      deallocate non-da fields: true
      interpolation type: unstructured
    gradient norm reduction: 1e-3
    ninner: 50
```

| querystr | Target |
|----------|--------|
| `"variational/minimizer/algorithm"` | `algorithm: DRPCG` |
| `"variational/iterations/0/geometry"` | First geometry block |
| `"variational/iterations/0/geometry/nml_file"` | `nml_file: ./namelist.atmosphere1` |
| `"variational/iterations/1"` | The entire second list element |

---

## 3. YAML Block

A contiguous range of lines `data[pos1:pos2]` belonging to a single node and all its children. The block boundary is determined by indentation: it ends when the next line at the same or lesser indentation is found (a peer or ancestor).

All the following are valid blocks:
```yaml
nml_file: ./namelist.atmosphere
```
```yaml
geometry:
  nml_file: ./namelist.atmosphere
  streams_file: ./streams.atmosphere
  deallocate non-da fields: true
  interpolation type: unstructured
```

---

## 4. Comment Handling

`hifiyaml` associates **leading comment lines** (immediately preceding a block, at ≤ same indentation) with the block below them.

```yaml
background error:
  covariance model: hybrid
  components:
  # BUMP BEC
  - covariance:
      covariance model: SABER
```
Here `# BUMP BEC` belongs to the `- covariance:` block.

To make a comment belong to a parent block, add an empty line after it:
```yaml
  components:
  # list of covariance models

  - covariance:
      covariance model: SABER
```
Now `# list of covariance models` belongs to the `components:` block.

**Notes:**
- Inline comments are preserved as-is (they're part of the line string)
- Comment indentation is often inconsistent in real files — hifiyaml handles this gracefully
- It is recommended to align comments with the related block

---

## 5. Indentation of Lists

Strictly, `-` should be indented as a child:
```yaml
iterations:
  - geometry:
      nml_file: ./namelist.atmosphere
```

But YAML allows the common shorthand where `-` is at the same level:
```yaml
iterations:
- geometry:
    nml_file: ./namelist.atmosphere
```

`hifiyaml` handles both styles. 

---

## 6. API Reference

### `load(fpath, replacements=None, pattern=r"@(\w+)@")`

Read a YAML file into `list[str]`. Optionally substitute template variables.

```python
data = hy.load("config.yaml")

# With @VAR@ substitution
data = hy.load("template.yaml", replacements={
    "analysisDate": "2024-01-15T00:00:00Z",
    "outputDir": "/data/output"
})

# With custom pattern (e.g., {{VAR}})
data = hy.load("template.yaml", replacements=reps, pattern=r"\{\{\s*(\w+)\s*\}\}")
```

### `get(data, querystr, do_dedent=False)`

Extract a block as a new list (includes leading comments).

```python
block = hy.get(data, "cost function/geometry")
block = hy.get(data, "cost function/geometry", do_dedent=True)  # remove parent indentation
full = hy.get(data, "")  # entire document
```

### `dump(data, querystr="", fpath=None, do_dedent=False)`

Print a block to stdout or write to a file.

```python
hy.dump(data, "cost function/geometry")                           # stdout
hy.dump(data, "cost function/geometry", "geometry.yaml")          # to file
hy.dump(data, "cost function/geometry", do_dedent=True)           # stdout, dedented
```

### `drop(data, querystr)`

Remove a block from data in-place (including leading comments).

```python
hy.drop(data, "cost function/jb evaluation")
```

### `modify(data, querystr, newblock)`

Replace a block with new content (string or list). Handles indentation alignment automatically.

```python
# Single-line replacement
hy.modify(data, "cost function/time window/begin", "begin: '2024-06-15T00:00:00Z'")

# Multi-line replacement (string)
new_geo = """\
geometry:
  nml_file: ./namelist.new
  streams_file: ./streams.new"""
hy.modify(data, "cost function/geometry", new_geo)

# Replacement from a file
newblock = hy.load("new_geometry.yaml")
hy.modify(data, "cost function/geometry", newblock)
```

### `get_start_pos(data, querystr="", stop_on_error=False, linestr="")`

Find the starting line index of a block. Returns `(position, error_message)`.

```python
pos, err = hy.get_start_pos(data, "cost function/geometry")

# Find by line content
pos, err = hy.get_start_pos(data, linestr="- filter: Temporal Thinning")
```

### `next_pos(data, pos, querystr="")`

Find the end boundary (exclusive) of a block starting at `pos`.

```python
pos1, _ = hy.get_start_pos(data, "cost function/geometry")
pos2 = hy.next_pos(data, pos1, "cost function/geometry")
# data[pos1:pos2] is the complete block
```

### `text_to_yblock(text)`

Convert a multi-line string to a list of lines.

```python
block = hy.text_to_yblock("key1: value1\nkey2: value2")
```

### `dedent(block)`

Remove common leading indentation from a block (in-place). Skips comment lines when determining indentation.

```python
block = ['    host: localhost', '    port: 5432']
hy.dedent(block)
# block is now ['host: localhost', 'port: 5432']
```

### `strip_indentations(ystr)`

Parse the indentation of a single line. Returns `(nspace, spaces_str, stripped_content)`.

```python
nspace, spaces, content = hy.strip_indentations("    host: localhost")
# nspace=4, spaces="    ", content="host: localhost"
```

### `strip_leading_empty_lines(block)`

Remove leading empty lines from a block (in-place).

---

## 7. Edge Cases & Limitations

- **Flow-style** (`[1, 2, 3]`, `{a: 1}`): Treated as a single opaque line
- **List of lists** (`- - - value`): Only the outermost list index is navigable
- **Multi-document YAML** (`---`/`...`): Works if keys are unique across documents
- **`- ` assumption**: Assumes exactly 2 characters for the list marker
- **Duplicate keys**: Only the first occurrence is found
- **`linestr` search**: Finds only the first matching line in the search range

# 5. Empty lines
Empty lines may be used to increase the readability of a YAML file.   
In `hifiyaml`, a YAML block does not have leading empty lines. So all empty lines will be treated as trailing empty lines.

# 6. Modify a list element
`hifiyaml` parses YAML files in the unit of lines, so when modifying a list element, be sure to include the leading `- ` in the new block, which will be used as a replacer. For example, if we plan to modify the first convariance model, we need to include `- ` before `covariance:` in the replacer YAML block:
```
- covariance:
    covariance model: SABER
    saber central block:
      saber block name: BUMP_NICAS
```
NOTE: If one wants to modify a list of list (of list ...), one can do that based on the first list block.    
For the following example, `drop(data, "0")` and `drop(data, "0/0/0")` operate on the same line
```
- - - var_name: Temperature
```
# 7. get the start position of a plain linestr
For the `def get_start_pos(data, querystr="", ignore_error=False, linestr="")` function, most time, we use `querystr` to reach a YAML block by descending the YAML tree structure. But since `hifiyaml` operates in unit of lines, we can also find the start position of a given line directly based on a `linestr`.
For example, we can retrieve the `Temporal Thinning` filter block directly in an observer without tracking through the tree structure.
```
get_start_pos(data, linestr="- filter: Temporal Thinning", ignore_error=True)
```
This is usually used when the given `linestr` is unique in a YAML block otherwise it only finds the fist occurrence. One may iterate this process to find the nth occurrence.

# 8. Flow style and block style of a list or dictionary
Flow style: 
```
numbers: [1, 2, 3,
      4, 5, 6]
```
Block style:
```
numbers:
  - 1
  - 2
  - 3
```
Similarly, we have flow style and block style for a dictionary:
```
person: {name: Alice, age: 30, city: Denver}
```
```
person:
  name: Alice
  age: 30
  city: Denver
```
For the flow style, `hifiyaml` supports operating on the whole line instead of individual blocks.

# 9. Need more capabilities?
`hifiyaml` provides a list of lines. If a capability is not provided by `hifiyaml`, one can always use existing functions to find the location of the target block and then do more granularity processing using Python.    
`hifiyaml` welcomes contributions of more capabilities.