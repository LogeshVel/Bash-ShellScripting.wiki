### Shebang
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


### Comments

Using ```#``` infront of the line is the comment in the script.


### type

To check whether the command is the shell built in we can use ```type``` command.


Example

```type echo```
```type -a echo```

![image](https://user-images.githubusercontent.com/69865283/180640563-bc2277d2-7eeb-4fcb-a5df-f84948e79444.png)


### expr

```expr``` - evaluate expressions

![image](https://user-images.githubusercontent.com/69865283/181800013-2d638bf9-f816-449b-9f35-4d7574bf5dff.png)



### uptime

To check the uptime of the system
```uptime```

![image](https://user-images.githubusercontent.com/69865283/180640590-197ab147-57cd-4f74-9e48-e2e10ff52a88.png)

uptime is not a shell builtin.

![image](https://user-images.githubusercontent.com/69865283/180640663-2b856703-de86-4da3-b7c5-a15cbca9045f.png)

### variable

```VARIABLENAME='value'```
There should be no space before or after the ```=``` sign

![image](https://user-images.githubusercontent.com/69865283/180640730-ccf33ecb-c81c-4661-bba7-026f2d186559.png)

![image](https://user-images.githubusercontent.com/69865283/180640739-0f2f5520-3fa1-4be0-9129-7db660969ad1.png)


Valid and invalid variable names

![image](https://user-images.githubusercontent.com/69865283/180640911-7cac7f72-401a-4adb-9ccc-e619c481695d.png)

**Single qoutes prevents the expansion of the variables.(The characters inside the single qoute is displayes as it is. no interpretation)**

![image](https://user-images.githubusercontent.com/69865283/180641025-c73c677a-b24b-4bcd-9e99-b74e57cc879b.png)


Appending variables and/or using variables in the test

![image](https://user-images.githubusercontent.com/69865283/180641682-0aa54a93-2cb1-4f81-a6de-9e68b7f69b25.png)


### UID, EUID, whoami, id 

UID and EUID : User ID and Effective User ID (most of them are same almost all time)

whoami -  print effective user

id - print real and effective user and group IDs


![image](https://user-images.githubusercontent.com/69865283/180642593-be397f91-97d3-4f12-884d-ee7a2e9c3f6a.png)


### $() and ``

To store the command(output of the command) in a variable we can use either $(cmd) or `cmd`

![image](https://user-images.githubusercontent.com/69865283/180642858-a60faacf-aba7-4e2a-9aa0-54ba0857fb05.png)

![image](https://user-images.githubusercontent.com/69865283/180642889-ef77f5db-e1a3-49bf-aa36-4a01566e4f32.png)


### ; (semicolon)

Semicolon is used to send the multiple commands at a time.

```cmd; cmd; ...```

The Space before and after the ```;``` doesn't matter.

![image](https://user-images.githubusercontent.com/69865283/180643580-f71cb6f3-a4ea-415c-80c6-d3f75f4076e0.png)


### ps, kill

 ps - report a snapshot of the current processes.

kill - send a signal to a process

![image](https://user-images.githubusercontent.com/69865283/180643933-a222442a-0f65-4397-847d-f5a6fc3f2b6b.png)

To Kill the running process

```kill -9 <pid>``` 

Get the pid from the ```ps``` command


![image](https://user-images.githubusercontent.com/69865283/180643870-6822d468-beb7-4b70-9e05-6af99acdfa55.png)


### !! - previous cmd alias

Executes the previous command. ```!!``` acts as an alias to the previous command.


![image](https://user-images.githubusercontent.com/69865283/180649768-e5904587-55a0-4336-8efe-03e4079d08d6.png)


### ? - exit status

Exit status of the previous command execution is stored in the special variable ```?```

```echo $?```

![image](https://user-images.githubusercontent.com/69865283/180649956-101eb12c-b0bb-45e8-ab3a-b0488383bc8d.png)


### !$ - previous argument

![image](https://user-images.githubusercontent.com/69865283/182989353-f5408bf3-f32c-4e4b-815e-efe313967daf.png)


### !<partial_cmd> - previous match command

T<partial_cmd> - should be only the command name not the args or options.


![image](https://user-images.githubusercontent.com/69865283/182989509-6c5efb38-ca9f-4655-8de8-198f0b9c8e44.png)

only the command name no extra args. ```!<partial_cmd>``` matches the last recently executed command.

![image](https://user-images.githubusercontent.com/69865283/182990044-e4110aca-6308-4451-91a2-57508eddeef9.png)


### ```[[ CONDITIONAL EXPRESSIONS ]]```

```[[``` is a shell keyword

![image](https://user-images.githubusercontent.com/69865283/180818349-ddb1cfde-eb09-43df-a752-9197001d3620.png)

To know more about the Conditional Expression see the man page of the bash and search for 'CONDITIONAL EXPRESSIONS'

```man bash```

There you can find all the CONDITIONAL EXPRESSIONS to use in [[ ]].

[Example code in this repo](https://github.com/LogeshVel/Bash-ShellScripting/tree/main/bash_scripts/if_statement/is_exists)


### $(( ARITHMETIC EVALUATION ))

```$(( ARITHMETIC EVALUATION ))```


![image](https://user-images.githubusercontent.com/69865283/182746840-a2398649-b844-493c-bf5e-50abb34539c3.png)

It is optional to use the $ sign for the variable used inside the Arithmetic EVALUATION


![image](https://user-images.githubusercontent.com/69865283/182747380-1d48f037-7cec-4c6a-a42d-c7454145bb75.png)

To know more about the ARITHMETIC EVALUATION see the man page of the bash and search for 'ARITHMETIC EVALUATION'



#### increment/decrement

![image](https://user-images.githubusercontent.com/69865283/182747628-59c7972d-60de-4541-93d9-ecca823697e4.png)

### let

```let arg [arg ...]```
    
Evaluate arithmetic expressions.
    
Evaluate each ARG as an arithmetic expression.

![image](https://user-images.githubusercontent.com/69865283/182748156-3c132816-95c7-4b05-9e14-28fe4c642370.png)

Example:

![image](https://user-images.githubusercontent.com/69865283/182748210-80587907-7501-4c92-9d32-fafa7e9dfc52.png)




