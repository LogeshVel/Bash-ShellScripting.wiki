# Shell Scripting


#### Shebang
```#!``` The first line of the script is used to mention the interpreter of this script.

The Shebang is an optional one. 

Either we can provide the shebang and make the file executable by ```chmod +x <filename>``` or ```chmod 755 <filename>``` and then just execute that file

Or just ignore the shebang and then execute the file by ```bash <filename>```


chmod permission numbers
```
r - 4
w - 2
x - 1
```

Example. 
        
```#!/bin/bash``` in the first line tells that this script will be interpreted by the bash shell.

```#!/usr/bin/python``` in hte first line tells that this scrpit will be interpreted by the Python.


#### Comments

Using ```#``` infront of the line is the comment in the script.


#### type

To check whether the command is the shell built in we can use ```type``` command.


Example

```type echo```
```type -a echo```

![image](https://user-images.githubusercontent.com/69865283/180640563-bc2277d2-7eeb-4fcb-a5df-f84948e79444.png)


#### uptime

To check the uptime of the system
```uptime```

![image](https://user-images.githubusercontent.com/69865283/180640590-197ab147-57cd-4f74-9e48-e2e10ff52a88.png)

uptime is not a shell builtin.


