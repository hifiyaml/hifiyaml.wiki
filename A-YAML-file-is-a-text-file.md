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
4. A list: for 1-3, adding a leading `-` to make it an element of a list
```
- wate_vapor_mixing_ratio_wrt_moist_air
......
- geometry:
  .....
- filter: Bounds Check
...
```
Note: if a line contains a bare `-`, it means `- null`, i.e. a list with one `null` element.

5. A comment, starting with `#`
```
# Bounds Check (ObsValue)
```

Note: for all 1-5, they may have leading empty spaces and/or trailing comments.
```
                  name: MetaData/timeOffset # units: s
```

6. 