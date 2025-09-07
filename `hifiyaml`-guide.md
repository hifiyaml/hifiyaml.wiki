# 1. `querystr`
`hifiyaml` treats a YAML file as a list of lines (or strings with trailing empty spaces stripped).  

A YAML file contains data in a tree data-structure. When we want to get a final scalar value, we start from a `root key` (or `root index`), descend along a path to the final leaf scalar.    
In the following example YAML file, `variational/iterations/0/geometry/nml_file` is the descending path to get the scalar `./namelist.atmosphere1`. Such a path is called a `querystr` in `hifiyaml`.
```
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
# 2. YAML block
`hifiyaml` treats a series of lines at the same indentation level as a YAML block. It can be the whole YAML data or only a small part of it.    
For the example in 1, all the following parts are YAML blocks:
```
nml_file: ./namelist.atmosphere
```
```
nml_file: ./namelist.atmosphere
streams_file: ./streams.atmosphere
deallocate non-da fields: true
interpolation type: unstructured
```
# 3. Indentation of a list
Strictly, we should always indent the list entries, i.e. `-` should start at a child level from an ancestor.
For the example in 1, the `iterations/0` list entry should be as follows (i.e. add two indentations after the `iterations:` line):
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
It is great to follow this rule. But since `-` is a special character, most YAML parsers are flexible to handle the situation even the needed indentations are not added (such as the example in 1).
# 4. Comment
`hifiyaml` favors leading comment lines. It indicates the comment lines immediately precede a YAML block without being interrupted by any non-comment lines.  
In the following example, the comment `# BUMP BEC` will be included in the `- convariance:` block instead of the `components:` block.
```
background error:
  covariance model: hybrid
  components:
  # BUMP BEC
  - covariance:
      covariance model: SABER
```
But one can explicitly make it belong to a given block by adding extra empty line before/after the comment as follows:
```
background error:
  covariance model: hybrid
  components:
  # list of covariance models

  - covariance:
      covariance model: SABER
```
In the above example, the comment line `# list of covariance models` belongs to the `components:` block.  

Note:     
a. in-line comments are treated as is, no special attention, such as:
```
background error:
  covariance model: hybrid   # hybrid data assimilation
```
b. It is always recommended to align the comment line with related YAML block, such as:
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
Nevertheless, `hifiyaml` can handle inconsistent comment indentations, but it will try to do alignments when possible in the dump(..), modify(..) etc functions.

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