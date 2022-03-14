# What is it used for ?
The path argument allows you to alter the directory in which permscan will look into. By default, it will look into the current directory (./)
# How to use it ?
The syntax is as follows:
```console
permscan [OPTIONS] <path>
```
## Examples
Here are some examples:
```console
permscan --owner root /bin
```
```console
permscan --user ?rw* --group ?r-* /home/jack
```
```console
permscan --other ?--- -i /root
```