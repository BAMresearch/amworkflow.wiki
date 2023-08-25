Indicator is a list variable consisting of 5 ints in the workflow which represent separate small tasks converted and split from user's command. It convey the signal through every worker function and can be also changed by them if necessary.

The first two digits describe how the model will proceed, for example, edit the model, remove the model. The next two digits describe the status of (imported) files. For example, upload the file, use existing file or delete the file. The last digit describe if the values are given.

| 0 | 1 | 2 | 3 | 4 |comment|
| --- | --- | --- | --- | --- | --- |
|0|||||Model name is found in db.|
||1||||Edit selected model profile.|
||2||||Remove selected model profile.|
|1|||||Model name not found. Create new profile with the given name.|
||3||||Model Parameter is given by user inputs.|
|||0|||Import file not specified in user inputs.|
||||1||Model Profile includes an import file.|
||||2||Replace the import file either by md5 or a file path from user input.|
|||1|||Import file not specified in user inputs.|
||||0||same file found in db with the one from user input.|
||||1||No existing file, upload the file in db.|
||||2||Remove import file specified by use input.|
|||||0|No gpv is given from user input.|
|||||1|Gpv is given.|
 