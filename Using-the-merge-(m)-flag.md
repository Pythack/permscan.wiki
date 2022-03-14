# What is it used for ?
If the merge (m) flag is present, the files printed will be those that match at least one of the criteria. If the invert (i) flag is present as well, the files printed will be those that don’t match at least one of the criteria. 
# How to use it ?
The syntax is as follows:
```console
permscan [OPTIONS] -m
```
## Examples
Here are some examples:
```console
permscan --owner root --user ?r** -m
```
```console
permscan --user ?r-x --group ?r-* -m
```
```console
permscan --owner root --group ?r-x -m
```