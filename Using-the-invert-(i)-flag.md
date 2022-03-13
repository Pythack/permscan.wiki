# What is it used for ?
If the invert (i) flag is present, the files printed will be those that don’t match each criteria. If the merge (m) flag is present as well, the files printed will be those that don’t match at least one of the criteria. 
# How to use it ?
The syntax is as follows:
```console
permscan [OPTIONS] -i
```
## Examples
Here are some examples:
```console
permscan --owner root -i
```
```console
permscan --user ?r-x -i
```
```console
permscan --group ?--x -i
```