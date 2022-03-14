# What is it used for ?
The owner option allows you to filter your files based on the owner of the file. 
# How to use it ?
The syntax is as follows:
```console
permscan --owner user[:group]
```
## Examples
Here are some examples:
```console
permscan --owner root
```
```console
permscan --owner root:root
```
```console
permscan --owner ubuntu:root
```