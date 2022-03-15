# What is it used for ?
If the all (a) flag is present, `permscan` will not ignore entries starting with `.`. 
# How to use it ?
The syntax is as follows:
```console
permscan [OPTIONS] -a
```
## Examples
Here are some examples:
```console
permscan --owner root -a
```
```console
permscan --user ?r-x -a
```
```console
permscan --group ?--x -a
```