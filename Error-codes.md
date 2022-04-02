## You can print error codes by using the [exit-info](https://github.com/Pythack/permscan/wiki/Using-the-exit-info-(e,-exit-info)-flag) flag

## Error codes table
| Code | Error |
|:----------------------------------------------------|:----------------------------------------------------|
|2                                                    | path does not exists|
|22                                                   | update - illegal version argument|
|60                                                   | update - connection timed out|
|3                                                    | failed to get files|
|5                                                    | failed to print results|
|-1                                                   | unknown error|
## When does those errors occurs and what to do

#### path does not exists
This error occurs when the path argument you entered doesn't exists on your filesystem.

#### update - illegal version argument
When updating, you are asked to enter the version you need, along with a list of version. This error occurs when the version you've entered does not exists.

#### update - connection timed out 
This error occurs when the update function failed to connect to the github api. Some possible reasons are : 
* You aren't connected to the internet
* The github api is down
* A broken release

If the reason isn't any of the above, you can [send us a bug report](<https://github.com/Pythack/permscan/issues/new?assignees=&labels=&template=bug_report.md&title=>)

#### failed to get files
This error occurs when permscan fail to get files using ls. It usually occurs if ls is not installed (has been deleted since it is preinstalled on macos and linux)

#### failed to print results
This error occurs when permscan fails to print results to stdout

#### unknown error 
When an unknown error occurs, don't hesitate to [send us a bug report](<https://github.com/Pythack/permscan/issues/new?assignees=&labels=&template=bug_report.md&title=>)
