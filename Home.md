# Shell Scripting

We can use ```type``` command to check whether the command or is what type shell builtin or ...

example:


```type ps```

## SHELL

To check which shell type currently using, we could use the ```SHELL``` variable

![image](https://user-images.githubusercontent.com/69865283/181788794-60723ef9-fcf4-47f4-927d-a8ed887e1ff3.png)

## command

```command``` Execute a simple command or display information about commands.

Its just used to execute the command and also by using the ```-v``` flag we could see the some information about that program.

![image](https://user-images.githubusercontent.com/69865283/181805249-40e0e568-d41e-4094-b4e7-513eea5154a0.png)


## os-release

![image](https://user-images.githubusercontent.com/69865283/181917527-f1aaaa18-146b-4dcd-907a-aa4b74e0dd20.png)

## grep

```grep```  searches  for  PATTERNS in each FILE.

![image](https://user-images.githubusercontent.com/69865283/181917830-88fb4db1-0002-4928-b483-3ade23070ad4.png)


## man bash

To see all available **shell variables** and much more.

```man bash```

Here are some of the shell variables


![image](https://user-images.githubusercontent.com/69865283/180686010-13b7660f-d567-4cfd-9c48-a9dcfe1f4864.png)

![image](https://user-images.githubusercontent.com/69865283/180692455-b7117566-bbff-4f39-adee-8e58ad4793b6.png)


## printenv 

```printenv``` - print all or part of environment

![image](https://user-images.githubusercontent.com/69865283/180687586-aebe8faf-d6ef-4a21-8579-2424ca9adc30.png)


## date

```date``` - print or set the system date and time

To print the date in our required format ```date +YOUR_FORMAT```

__See the available formats in the man page__

![image](https://user-images.githubusercontent.com/69865283/180692271-897a9af9-8ad4-42d0-aaab-a59dc31d7ded.png)


## /usr/local/bin

What's the suitable location to place the script that is shared with some users.

```/usr/local/bin```

[Linux Foundation FHS](https://refspecs.linuxfoundation.org/FHS_3.0/fhs/ch04s09.html)

![image](https://user-images.githubusercontent.com/69865283/182063332-5a046e44-e50e-4086-aff6-f797a5b57413.png)

## find

```find``` - search for files in a directory hierarchy **recursively**

```find <from_path> -type <FILE_TYPE> -name <NAME_OF_FILE>```

-type <c>
              File is of type c:

              b      block (buffered) special

              c      character (unbuffered) special

              d      directory

              p      named pipe (FIFO)

              f      regular file

              l      symbolic  link; this is never true if the -L option or the -follow option is in effect, unless the symbolic link is broken.  If
                     you want to search for symbolic links when -L is in effect, use -xtype.

              s      socket

              D      door (Solaris)

              To search for more than one type at once, you can supply the combined list of type letters separated by a comma `,' (GNU extension).

-name 

name of the file or dir, supports the wildcard masks.


![image](https://user-images.githubusercontent.com/69865283/182750944-ea78a303-04ea-4e71-a1fa-6e69dd1d4ce7.png)

