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
For the example in 1, all the following parts are YAML blocks
```nml_file: ./namelist.atmosphere
```
```
nml_file: ./namelist.atmosphere
streams_file: ./streams.atmosphere
deallocate non-da fields: true
interpolation type: unstructured
```
Note: If no required extra indentations before a `-`, `hifiyaml` will add them internally, i.e. `-` will always be indented inside `hifiyaml`.    
For the example in 1, the `iteration:` dictionary entry should actually be as follows (i.e. add two indentations after the `iterations:` line:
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
Strictly, one needs to follow this indentation rule when creating a YAML file. But since `-` is a special character, so most YAML parsers are flexible to handle this inconsistent indentation.