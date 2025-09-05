# 1. `querystr`
`hifiyaml` treats a YAML file as a list of lines (or strings without trailing empty spaces stripped).  

A parsed YAML data is like a tree. If we want to get a final scalar value, we start from a `root key` (or `root index`), descend along a path to the final key before reaching a leaf scalar.    
In the following example YAML file, `variational/iterations/0/geometry/nml_file` is the descending path to get the scalar `./namelist.atmosphere`. Such a path is called `querystr` in `hifiyaml`.
```
variational:
  minimizer:
    algorithm: DRPCG
  iterations:
  - geometry:
      nml_file: ./namelist.atmosphere
      streams_file: ./streams.atmosphere
      deallocate non-da fields: true
      interpolation type: unstructured
    gradient norm reduction: 1e-3
    ninner: 50
  - geometry:
      nml_file: ./namelist.atmosphere
      streams_file: ./streams.atmosphere
      deallocate non-da fields: true
      interpolation type: unstructured
    gradient norm reduction: 1e-3
    ninner: 50
```
# 2. YAML block
`hifiyaml` treats a series of lines at the same indentation level as a YAML block, which can be the whole YAML data of a part of it.    
For the example in 1, all the following parts are YAML blocks:
```nml_file: ./namelist.atmosphere
```
```
nml_file: ./namelist.atmosphere
streams_file: ./streams.atmosphere
deallocate non-da fields: true
interpolation type: unstructured
```
Note: `-` always means starting a child level from an ancestor even it is not indented as expected.    
For the example in 1, the `iterations/0` list entry should be as follows (i.e. add two indentations after the `iterations:` line:
```
  iterations:
    - geometry:
        nml_file: ./namelist.atmosphere
        streams_file: ./streams.atmosphere
        deallocate non-da fields: true
        interpolation type: unstructured
      gradient norm reduction: 1e-3
      ninner: 50
```
It is great to follow this rule. But since `-` is a special character, most YAML parsers are flexible to handle the situation even the needed indentations are not added.
# 3. Comment
`hifiyaml` favors leading comment lines, which immediately precede a YAML block.  
In the following example, the comment `# BUMP BEC` will be included in the `- convariance:` block instead of the `components:` block.
```
background error:
  covariance model: hybrid
  components:
  # BUMP BEC
  - covariance:
      covariance model: SABER
```
But one make it belong to the `components:` block by adding extra empty line after the comment as follows:
```
background error:
  covariance model: hybrid
  components:
  # list of covariance models

  - covariance:
      covariance model: SABER
```
Note: 
a. in-line comments are treated as is, no special attention, such as:
```
background error:
  covariance model: hybrid   # hybrid data assimilation
```
b. It is always recommended to align the comment with related YAML block, such as:
```
background error:
  covariance model: hybrid
  components:
  # BUMP BEC
  - covariance:
      covariance model: SABER
```
instead of
```
background error:
  covariance model: hybrid
  components:
# BUMP BEC
  - covariance:
      covariance model: SABER
```
Nevertheless, `hifiyaml` can handle inconsistent comments, but it will try to do alignments when dump(..), modify(..) etc.

# 4. Empty lines
Empty lines may be used to increase the readability of a YAML file.   
In `hifiyaml`, a YAML block does not have leading empty lines. So all empty lines will be treated as trailing empty lines.

# 5. Modify a list element
`hifiyaml` parses YAML files in the unit of lines, so when modifying a list element, be sure to include the leading `- ` in the new block to be used as a replacement. For example, if we plan to modify the first convariance model, in the replacement YAML block, we need to include `- ` before `covariance:`
```
- covariance:
    covariance model: SABER
    saber central block:
      saber block name: BUMP_NICAS
```
NOTE: If one wants to modify list of list (of list ...), one needs to do that based on the first list block.    
For the following example, `drop(data, "0")` and `drop(data, "0/0/0")` operate on the same line
```
- - - var_name: Temperature
```
# 6. get the start position of a plain linestr
For `def get_start_pos(data, querystr="", ignore_error=False, linestr="")`, most time, we use `querystr` to reach a YAML block by descending the YAML tree structure. But since `hifiyaml` operates in unit of lines, we can find the start position of a given line directly by passing a `linestr`.
For example, we can retrieve the `Temporal Thinning` filter block directly in an observer without tracking through the tree structure.
```
get_start_pos(data, linestr="- filter: Temporal Thinning", ignore_error=True)
```
This is usually used when the given `linestr` is unique in a YAML block otherwise if only finds the fist occurrence. One may iterate this process to find the nth occurrence.
# 7. Flow style and block style of a list or dictionary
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