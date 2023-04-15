## sleep

```sleep``` - delay for a specified amount of time

sleep NUMBER[SUFFIX]...

Pause for NUMBER seconds.  SUFFIX may be 's' for seconds (the default), 'm' for minutes, 'h' for hours or 'd' for days.  Unlike most implementations that require NUMBER be an integer, here NUMBER may be an arbitrary floating point number.  Given two or more arguments, pause for the amount of time specified by the sum of their values.

Example : Waited for 2 seconds, 1 sec and 1 mint 

![image](https://user-images.githubusercontent.com/69865283/181057230-fc7788e2-b161-4ff5-9125-4b2fa9268a73.png)


## which

```which``` - locate a command

which [-a] filename ...

-a     print all matching pathnames of each argument

![image](https://user-images.githubusercontent.com/69865283/181052959-f8b07a54-f5ce-45a6-b16f-d080e166293e.png)


## fold

```fold``` - wrap each input line to fit in specified width

       -b, --bytes
              count bytes rather than columns

       -s, --spaces
              break at spaces

       -w, --width=WIDTH
              use WIDTH columns instead of 80

![image](https://user-images.githubusercontent.com/69865283/180822377-56414a11-5724-40a8-9447-9ec2b3a09faa.png)


Using stdin

![image](https://user-images.githubusercontent.com/69865283/180822715-7950520c-d81f-4ac1-87fd-59b44ec7cc66.png)

## shuf

```shuf``` - generate random permutations

Write a random permutation of the input lines to standard output.

With no FILE, or when FILE is -, read standard input.

```shuf``` shuffles only the lines not the characters. So we have to make them as line using fold and make ```shuf``` to shuffle

![image](https://user-images.githubusercontent.com/69865283/180823794-63739abf-276f-4836-9d4a-d134e7459148.png)


## read

Read a line from the standard input and split it into fields.

The line is split into fields as with word splitting, 

- and the first word is assigned to the first NAME, 

- the second word to the second NAME, and so on, 

- with any leftover words assigned to the last NAME.

If no NAMEs are supplied, the line read is stored in the REPLY variable.

![image](https://user-images.githubusercontent.com/69865283/180652495-4f2e015f-8a6d-48e7-baae-7bc3dfb7157a.png)

![image](https://user-images.githubusercontent.com/69865283/180652537-f12f5343-3aac-4f75-bc5d-3109db072355.png)

![image](https://user-images.githubusercontent.com/69865283/180652582-5ea8063b-c3d8-42fb-a584-91a68d3b0ad3.png)

![image](https://user-images.githubusercontent.com/69865283/180652601-2a2f128b-f8c0-4251-87c1-d2152a8f4484.png)

![image](https://user-images.githubusercontent.com/69865283/180652748-96e4e3fd-45b0-41c5-8058-5319ffd619af.png)


## head

```head``` - output the first part of files

Print the first 10 lines of each FILE to standard output.

With no FILE, or when FILE is -, read standard input.

_reading n line_

![image](https://user-images.githubusercontent.com/69865283/180817629-03bde96f-a83c-48a0-b2b7-88672b825fc5.png)

_with verbose_

![image](https://user-images.githubusercontent.com/69865283/180817808-96ba9da0-a593-4770-a68f-34f78e5ab21e.png)

_read all line but not last n lines_

neglected last 10 lines ```n -10``` 

![image](https://user-images.githubusercontent.com/69865283/180818005-d27f2a62-0605-43b6-9f7e-a07d1770aa77.png)


To print n bytes

```-c n```

![image](https://user-images.githubusercontent.com/69865283/180818711-55a194c3-d50e-4d3e-9baf-9fb35d68f9c5.png)

Using stdin

```echo "strings" | head -c 2```

![image](https://user-images.githubusercontent.com/69865283/180819632-a85384f3-a4e9-4042-9f49-a548b35b4a66.png)

## hash

```hash``` - hash database access method

Remember or display program locations.
    
Determine and remember the full pathname of each command NAME.

Here in the below image we could see that the ```nano``` comamnd path is hashed. Which means even if we delete the program from that path the bash will still try to access that path since it is hashed(cache). We also need to clear the hash.

![image](https://user-images.githubusercontent.com/69865283/180911285-0a45efa3-1802-4334-b44b-676d586105ea.png)

To list the hashs

```hash -l```

![image](https://user-images.githubusercontent.com/69865283/180911354-38d88880-48ac-4b22-babe-b08a92fc2ab3.png)

To delete the hash table

```hash -r```

![image](https://user-images.githubusercontent.com/69865283/180911476-b3c6d0fa-e0a4-4437-8170-cbc510d94324.png)

## basename

```basename``` - strip directory and suffix from filenames

Print NAME with any leading directory components removed.  If specified, also remove a trailing SUFFIX.

       -a, --multiple
              support multiple arguments and treat each as a NAME

       -s, --suffix=SUFFIX
              remove a trailing SUFFIX; implies -a


EXAMPLES
       basename /usr/bin/sort
              -> "sort"

       basename include/stdio.h .h
              -> "stdio"

       basename -s .h include/stdio.h
              -> "stdio"

       basename -a any/str1 any/str2
              -> "str1" followed by "str2"


![image](https://user-images.githubusercontent.com/69865283/180912724-016c4340-f29f-4c09-b1fe-d4610c4ce364.png)


## dirname

```dirname``` - strip last component from file name

Output each NAME with its last non-slash component and trailing slashes removed; if NAME contains no /'s, output '.' (meaning the current directory).


EXAMPLES
       dirname /usr/bin/
              -> "/usr"

       dirname dir1/str dir2/str
              -> "dir1" followed by "dir2"

       dirname stdio.h
              -> "."

![image](https://user-images.githubusercontent.com/69865283/180913038-499d1598-f9ec-4f7a-8814-2d9c2556a7fc.png)


## cli args

Positional parameters, passed from command line to script, passed to a function

$0, $1, $2, etc.

- $0 tells the script name
- $1 first arg
- so on...


- $# Number of command-line arguments or positional parameters
- $* All of the positional parameters
- $@ same as $*

```
#!/bin/bash

echo "* : $*"
echo "# : $#"
echo "@ : $@"

echo "exit"
```

![image](https://user-images.githubusercontent.com/69865283/180915008-420511df-c8af-434c-803d-e4848a4d64a4.png)


### Special parameters

```$*``` is equivalent to ```$1c$2c...```, where c is the first character of the value of the IFS variable.  If IFS is unset, the parameters are separated by spaces.

```$@``` is equivalent to ```"$1" "$2" ...```

The only difference between $@ and $* is observed only when they have been used inside the double quotes.
```
 $@   ==  $*
"$@" != "$*"
```
same cmd comparison

```
$@   == "$@"
$*   != "$*"
```

"$*" considers all the positional arguments passed as an single word separated by space (first IFS - mentioned in the below image)


![image](https://user-images.githubusercontent.com/69865283/181045490-f3978cd0-65fb-46a3-a79e-31d21499d16d.png)


![image](https://user-images.githubusercontent.com/69865283/180914428-5f99b872-964c-401e-b705-101cb8d3db65.png)




## if statement

Syntax

```
if [[ expression ]]
then
    ...
else
    ...
fi
```

**There should be a space before and after the```expression```**

Example:

```
a=1

if [[ "${a}" -eq 1 ]]
then
    echo "variable a is equal to one"
else
    echo "variable a is not equal to one"
fi
```

The above if expression can also be written as ```"$a" -eq 1``` or ```$a -eq 1```

### elif

We can also use the ```elif [[ expression ]]``` for the multiple condition check

Example:

```
read -p "Enter any number : " NUM

if [[ $NUM = 0 ]]
then
    echo "I didn't expect 0 as the input"
    exit 0
elif [[ $NUM -lt 11 ]]
then
    echo "Between 1 and 10"
    exit 0
else
    echo "Greater than 10"
    exit 0
fi
```

## for

```for``` : for NAME [in WORDS ... ] ; do COMMANDS; done

```
for USER in $@
do
    echo "Supplied user - $USER"
done
```

![image](https://user-images.githubusercontent.com/69865283/180917724-fa7b54ef-0499-466a-a9e5-845e24652d31.png)


Looping over the files in the given path

![image](https://user-images.githubusercontent.com/69865283/182033801-0060fea3-9da9-496b-824a-911eedd141bd.png)

In the given folder

![image](https://user-images.githubusercontent.com/69865283/182033888-0e3e60de-3c40-46dc-9aa9-e76334862dff.png)


## while

```while``` : while COMMANDS; do COMMANDS; done

**Syntax**
```
while [[ expression ]]
do
  cmds
done
```

Once the expression returns False then the while loop will be breaked.

## shift

```shift``` : shift [n]

Shift positional parameters.

_Say you have passed 5 arguments to the script then shift removes the $1 value and assigns $2 value to $1 and so on..._

![image](https://user-images.githubusercontent.com/69865283/181061653-e80016c9-f8dc-48e2-be0e-1af2a60540db.png)

```shift n``` - shifts n positional parameters

By default ```shift``` has n as 1

![image](https://user-images.githubusercontent.com/69865283/181062305-802ab96e-f44c-4399-9d58-c805cd8451ef.png)


## case

Execute commands based on pattern matching.

case WORD in [PATTERN [| PATTERN]...) COMMANDS ;;]... esac

```
case <WORD> in
  PATTERN1)
    cmds
    ;;
  PATTERN2)
    cmds
    ;;
esac
```

![image](https://user-images.githubusercontent.com/69865283/181539478-a1696d22-d671-460c-80c2-38b843797a16.png)


![image](https://user-images.githubusercontent.com/69865283/182395374-353c8949-efea-451c-931a-2de93d01779a.png)



## su

```su``` - run a command with substitute user and group ID

su allows to run commands with a substitute user and group ID.

When called without arguments, su defaults to running an interactive shell as root.


```su - <username>``` or ```su -l <username>```

Start the shell as a login shell with an environment similar to a real login

![image](https://user-images.githubusercontent.com/69865283/181151491-771583d2-9153-480e-88f2-e89d4d0c278c.png)

![image](https://user-images.githubusercontent.com/69865283/181151544-2c1b0e74-ba88-4cf5-a8ee-186bf598ba8d.png)


Pass command to the shell with the -c option.

```su -c <cmd> <username>```

![image](https://user-images.githubusercontent.com/69865283/181151851-9afa14a8-ae8a-48ee-98df-741d6888111c.png)

If the user is not passed then its by default uses the root user.

```su -c <cmd>``` 

```su -```


![image](https://user-images.githubusercontent.com/69865283/181152205-fca44897-01ee-483a-90c5-e69fffe4d30a.png)

-s - Run the specified shell instead of the default.

```su -s <shell>```

![image](https://user-images.githubusercontent.com/69865283/181153035-02bffb76-06c0-4097-a4c3-893a0908c16b.png)


### root user passwd reset

I have forgot my root password so I just resetted with the ```passwd <user>``` command. This command requires **sudo** access(which is the password of  the current user not the root user password).

[The primary difference between the two is the password they require: while 'sudo' requires current user's password, 'su' requires you to enter the root user password.](https://www.howtoforge.com/tutorial/sudo-vs-su/#:~:text='su'%20commands.-,Password,enter%20the%20root%20user%20password.)

![image](https://user-images.githubusercontent.com/69865283/181152607-fa6f11f8-2444-4407-9e65-dc9f16c57c6a.png)

## sudo

```sudo``` allows a permitted user to execute a command as the superuser or another user, as specified by the security policy.  The invoking user's real (not effective) user-ID is used to determine the user name with which to query the security policy.

Here in the below image I have given the password of the user _logesh_

![image](https://user-images.githubusercontent.com/69865283/181155387-6c012aff-a4ef-4640-bbbf-366dcc90c29f.png)

## redirection

Redirects stdout to the file and stdin from the file

[File redirection - ref](https://www.redhat.com/sysadmin/linux-shell-redirection-pipelining)

### output

we can redirect the standard output to some files using the ```>``` or ```>>```

syntax:

```cmd > filename```

**>>** is used to append the output to the contents that already exists in that file.

```cmd >> filename```

![image](https://user-images.githubusercontent.com/69865283/181282426-a239d68b-7714-45ce-a975-bde45dbe43e7.png)

Overide example:

![image](https://user-images.githubusercontent.com/69865283/181282598-cf4825b9-967b-4d31-85d1-594dd989d2d5.png)


Append example:

![image](https://user-images.githubusercontent.com/69865283/181283005-979dc62f-19c5-48e6-a2be-5804210ad25d.png)


### input

We can do input redirection to the commands that requires the stdin using ```<```.

Example using read command.

![image](https://user-images.githubusercontent.com/69865283/181285354-7be2f2bb-eab9-43df-a7dd-c4de21adde74.png)


Here the first line of the file is read and it is stored in the REPLY variable(the default variable where the read command will store If we haven't specified our own variable)

**FD**

File Descriptor 0 - STDIN

File Descriptor 1 - STDOUT

File Descriptor 2 - STDERR

By default the redirection takes 0 for input redirection and 1 for output redirection.

We could also explicitly mention them.

```FD<``` 

```FD>```

![image](https://user-images.githubusercontent.com/69865283/181290081-e690cee8-4a1c-4983-b78f-8511a55bc2bd.png)

![image](https://user-images.githubusercontent.com/69865283/181290284-c7a22406-5482-41a1-b5fd-33bdd3e2ba09.png)

**To redirect the error (FD 2) to the file we need to explicitly mention that since by default FD 1 is used for output redirection**

Head takes multiple inputs files but when the file doesn't exists then it will throws an error.

Default redirection redirects only the out 

I have explicitly mentioned the FD as 2 (STDERR)

![image](https://user-images.githubusercontent.com/69865283/181302760-7fc8462c-e7bb-4ed6-9165-d369cbd97a02.png)

**we could also redirect output to one file and the err to another file**

![image](https://user-images.githubusercontent.com/69865283/181303586-6a4c2aad-5858-4ca1-adaa-d1c965f8daac.png)


**To redirect both the STDOUT and STDERR to the same file use ```&>```**

To append use ```&>>```

![image](https://user-images.githubusercontent.com/69865283/181304577-3411da30-b018-4618-a9da-933c012417f7.png)

To redirect the err as out.

``` 2>&1``` - making err to consider as out. Here FD 2 is converted to FD 1

``` 1>&2 ``` converts FD 1(out) to FD 2(err)

```cat -n``` numbers all the lines. We can clearly see that without the error redirection the cat command only takes the out. After the redirection (err as out) cat numbers the error line as well

![image](https://user-images.githubusercontent.com/69865283/181305719-26e20d97-cd70-43e9-959b-2f3fa65cc3f1.png)

We can alse use ```|&```

![image](https://user-images.githubusercontent.com/69865283/181306232-86e0195c-3c7a-48c9-9603-6f5b0870af47.png)


![image](https://user-images.githubusercontent.com/69865283/181307666-6577e8bf-4cfc-4e19-a264-4dc7f206c941.png)


If we don't want to redirect the output/error to any file or to screen, also at the same time we don't need to display the output to the screen then we could redorect them to ```/dev/null```

example:

```echo "unwanted" > /dev/null```


## | pipe

We can use pipe to send one cmds output to the next cmd. Its not exactly same as redirection but **output of one command can be transfered to another command**

![image](https://user-images.githubusercontent.com/69865283/181286929-4f0cdd0e-ad42-418a-9575-bc302d0f3f68.png)



