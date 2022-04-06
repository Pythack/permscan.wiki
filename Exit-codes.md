## You can print exit codes by using the [exit-info](https://github.com/Pythack/permscan/wiki/Using-the-exit-info-(e,-exit-info)-flag) flag

## Error codes table
| Code | Meaning |
|:----------------------------------------------------|:----------------------------------------------------|
|0                                                    | success
|1                                                    | update - script failed
|2                                                    | path does not exists|
|3                                                    | failed to get files|
|4                                                    | update - failed to parse response|
|5                                                    | io error|
|60                                                   | update - connection timed out|
|-1                                                   | unknown error|

## When does those exit code appears and what to do

#### 0 | success
An exit code of 0 means that the program executed without any problem

#### 1 | update - script failed 
As we use [permscan-installer](<https://github.com/Pythack/permscan/blob/master/permscan-installer.sh>) as our update script, this means that permscan-installer failed. There could be a lot of reasons for that, so check the error messages

#### 2 | path does not exists
This error occurs when the path argument you entered doesn't exists on your filesystem.

#### 3 | failed to get files
This error occurs when permscan fail to get files using ls. It usually occurs if ls is not installed

#### 4 | update - failed to parse response
This error means that we successfully got the response from the github api but failed to parse it

#### 5 | io error
This is an input/output error, meaning that we either failed to get your input or failed to output something to the terminal

#### 60 | update - connection timed out 
This error occurs when the update function failed to connect to the github api. Some possible reasons are : 
* You aren't connected to the internet
* The github api is down
* A broken release

If the reason isn't any of the above, you can [send us a bug report](<https://github.com/Pythack/permscan/issues/new?assignees=&labels=&template=bug_report.md&title=>)


#### -1 | unknown error 
When an unknown error occurs, don't hesitate to [send us a bug report](<https://github.com/Pythack/permscan/issues/new?assignees=&labels=&template=bug_report.md&title=>)
