# 1. Basic YAML elements
A YAML file is a text file containing many lines of strings.  
At each line, it has the following possibilities:
1. A scalar
```
Alice
```
2. A dictionary key only,  ending with `:`
```
output:
```

3. A dictionary `key:value` pair
```
filename: mpasout.nc
```
4. A list: for 1-4, adding a leading `-` to make it an element of a list
```
- wate_vapor_mixing_ratio_wrt_moist_air
......
- geometry:
  .....
- filter: Bounds Check
...
- - 1
  - 2
  - 3
```
Note: if a line contains a bare `-`, it means `- ~` or `- null`, i.e. a list with one `null` element.

5. A comment, starting with `#`
```
# Bounds Check (ObsValue)
```

Note: for all 1-5, they may have leading empty spaces and/or trailing comments.
```
                  name: MetaData/timeOffset # units: s
```

# 2. Special situations
2.1. `&` anchor  
```
_member: &memberConfig
  date: &analysisDate '@analysisDate@'
  state variables: &incvars [water_vapor_mixing_ratio_wrt_moist_air, air_pressure_at_surface, air_temperature]
  stream name: ensemble
```
A anchor saves a YAML block (with indentation dedented) for future references (or aliasing).    
Usually users define anchors to achieve some limited programming capability and should not expect `hifiyaml` to explicitly parse them.  
Note: `&` must immediately precede the block you want to anchor. `- &anchor value` ← anchor a scalar block; `- &anchor`← anchor a list block (even with only a null element) or a dictionary block.

2.2. `<<:` as a key (override)
```
<<: *memberConfig
```
It follows by an alias (or a reference, i.e *) to a anchor. It means to replace this line with the given anchor block.  
2.3. `---` and `...`
Starting and ending of a YAML document. A YAML file may contain several documents.

2.4. `>`(fold, >+, >-), `|`(pipe) for multi-line scalars
```
comments: >
  First,
  Second.
```

2.5. `!!` YAML tags
This is used to explicitly define the type of a scalar
```
info:
  - name: !!str Alice
  - year: !!int 2008
  - renewed: !!bool false
```

2.6. `&xxxx;` special character
```
&@x20;
&#58;
&amp;
```