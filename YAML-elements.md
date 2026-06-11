# YAML Elements

A reference of YAML syntax elements and how `hifiyaml` handles them.

---

## 1. Basic Elements

A YAML file is a text file. Each line is one of:

### Scalar (bare value)
```yaml
Alice
```

### Dictionary key only (ends with `:`)
```yaml
output:
```

### Dictionary key-value pair
```yaml
filename: mpasout.nc
```

### List element (prefixed with `- `)
```yaml
- water_vapor_mixing_ratio_wrt_moist_air
- geometry:
    nml_file: ./namelist.atmosphere
- filter: Bounds Check
    minvalue: 100
```

A bare `-` means `- null` (a list element with a null value).

### Comment (starts with `#`)
```yaml
# Bounds Check (ObsValue)
```

### Lines with leading spaces and/or trailing comments
```yaml
                  name: MetaData/timeOffset # units: s
```

---

## 2. Special Elements

### 2.1. Anchors (`&`)

Anchors save a YAML block for reuse via aliases.

```yaml
_member: &memberConfig
  date: &analysisDate '@analysisDate@'
  state variables: &incvars [water_vapor_mixing_ratio_wrt_moist_air, air_pressure_at_surface]
  stream name: ensemble
```

**Rules:**
- `&` must immediately precede the block to anchor
- `- &anchor value` — anchors a scalar
- `- &anchor` followed by indented content — anchors a list or dict block

`hifiyaml` preserves anchors as-is (they are part of the line text) but does not resolve them.

### 2.2. Aliases (`*`) and Merge Key (`<<:`)

```yaml
<<: *memberConfig
```

This references an anchor. `hifiyaml` treats this as a normal key-value line — it does not expand aliases.

### 2.3. Document Markers (`---` and `...`)

Start and end of a YAML document. A single file may contain multiple documents. `hifiyaml` does not explicitly handle multi-document files, but works fine if keys are unique across documents.

### 2.4. Multi-line Scalars (`>`, `|`)

```yaml
comments: >
  First,
  Second.

script: |
  echo "hello"
  echo "world"
```

Variants: `>` (fold), `>+` (fold, keep trailing newlines), `>-` (fold, strip), `|` (literal).

`hifiyaml` treats these as a block of lines determined by indentation — it does not parse the scalar semantics.

### 2.5. YAML Tags (`!!`)

Explicit type declarations:
```yaml
info:
  - name: !!str Alice
  - year: !!int 2008
  - renewed: !!bool false
```

`hifiyaml` preserves tags as part of the line text.

### 2.6. Flow-style Collections

```yaml
variables: [temp, pressure, humidity]
options: {debug: true, verbose: false}
```

`hifiyaml` treats the entire line as a single opaque unit and hence need to modify the whole line together.

### 2.7. Special Characters (`&xxxx;`)

```yaml
&@x20;
&#58;
&amp;
```

These are XML/HTML-style character references sometimes found in YAML files. `hifiyaml` preserves them as-is (they are part of the line text).

---

## 3. How hifiyaml Handles Each Element

| Element | Handling |
|---------|----------|
| Key-value pairs | Navigable via querystr (`"parent/key"`) |
| List elements | Navigable via integer index (`"parent/0"`) |
| Comments | Preserved; leading comments attach to the block below |
| Anchors/Aliases | Preserved as line text; not resolved |
| Flow collections | Treated as single opaque lines |
| Multi-line scalars | Treated as indented block of lines |
| Tags (`!!`) | Preserved as part of line text |
| Document markers | Preserved; not used for navigation |