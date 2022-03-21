# What is it used for ?

The type option allow you to filter the search depending of the type of what you are searching

# How to use it ?

The syntax is as follows:
```console
permscan --type type-id
```

## List of types:

Type | `type-id`
--- | ---
regular file | -
directory | d
block file | b
character device file | c
named pipe file / pipe file | p
symbolic link file | l
socket file | s

## Examples

Here are some examples:
```console
permscan --owner root --type -
```
```console
permscan --user @r-- --type d
```
```console
permscan -mi --group @rwx --type s
```