# What is it used for ?
The owner option allows you to filter your files based on the owner of the file. 
# How to use it ?
The syntax is as follows:
```bash
permscan --owner user[:group]
```
## Examples
Here are some examples:
```bash
permscan --owner root
```
```bash
permscan --owner root:root
```
```bash
permscan --owner ubuntu:root
```