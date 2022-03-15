# What is it used for ?
If the recursive (r) flag is present, `permscan` will recursively traverse the folder. 
# How to use it ?
The syntax is as follows:
```console
permscan [OPTIONS] -r
```
## Examples
Here are some examples:
```console
permscan --owner root -r
```
```console
permscan --user @r-x -r
```
```console
permscan --group @--x -r
```