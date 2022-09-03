# Shell Scripting

What is shell script?

A file that contains a series of commands. 

Anything you can do on the command line can be automated by writing a shell script.

**In Linux everything is a File**. Everything is a file. 📁 

## type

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

## tar

```tar``` - an archiving utility

Usage:

To create tar file from the files or folders

```tar -c [-f ARCHIVE] [OPTIONS] [FILE...]```

**-c** is to create. **-f** is used to mentioned the tar file name, you can specify the additional options like **-v** for the verbose, finally files name and/or folders name

Example:

![image](https://user-images.githubusercontent.com/69865283/182985780-d590ef21-d859-4d7a-9d54-584c8fd18512.png)

If you have the folder to archive then instead of files array give the folder name

![image](https://user-images.githubusercontent.com/69865283/182985914-6e388d92-116b-416c-84a4-2b85c288f8f9.png)

**-t** is used to list the contents of the tar file

![image](https://user-images.githubusercontent.com/69865283/182986135-23a2c253-6b51-4ae0-95c0-84a817d02e85.png)


**-x** is used to Extract files from an archive.

![image](https://user-images.githubusercontent.com/69865283/182986336-b36e3bd1-656b-4f3c-9715-20db2d079ed8.png)


**-z** is used to to compress the file. (like _gzip_)

![image](https://user-images.githubusercontent.com/69865283/182987671-cbeb5375-3e1f-46c7-a25d-70a529549ca4.png)

**To extract the compressed tar using the tar command**

Note: When you are working with the tar compressed file always use the **-z** options.

![image](https://user-images.githubusercontent.com/69865283/182988222-a4458326-9d0e-493f-96c1-1bc043336840.png)

```tar``` command,
- ```-f``` to specify the archive file name
- ```-c``` to create
- ```-t``` to list the contents of the archive file
- ```-x``` to extract the archive file
- ```-z``` while working with the compressed archive
- ```-v``` is for verbosity



## gzip

```gzip``` compress files

Gzip reduces the size of the named files using Lempel-Ziv coding (LZ77).  Whenever possible, each file is replaced by one with the extension .gz

```gzip filename```

![image](https://user-images.githubusercontent.com/69865283/182986689-dc4016b9-0dcd-4ed2-a949-586fcd152d64.png)


## gunzip

```gunzip`` expand files

![image](https://user-images.githubusercontent.com/69865283/182986942-94c648c0-5c84-4de7-9ad1-1393a218be3d.png)


## echo

```echo``` display a line of text

**-e**     enable interpretation of backslash escapes

![image](https://user-images.githubusercontent.com/69865283/183100172-09b0af5d-1671-491c-8aa3-e83dd79a2061.png)


## du

```du``` - estimate file space usage

![image](https://user-images.githubusercontent.com/69865283/183243451-9181008e-166f-464e-bb47-351e1a9d452d.png)

```-h``` human readable

![image](https://user-images.githubusercontent.com/69865283/183243546-3a573943-13df-4a26-8431-c58eb49ffb1e.png)

## ln

```ln``` creating links between files

By default, the ln command creates hard links. To create a symbolic link, use the ```-s``` (--symbolic) option.

The ```ln``` command syntax for creating symbolic links is as follows:

```
ln -s [OPTIONS] FILE LINK
```

Source file (My script)

![image](https://user-images.githubusercontent.com/69865283/188262036-dac8d09d-eaa5-4728-9a2d-c4e01dbeb2d6.png)

Linking the file to form a Global cmd.

![image](https://user-images.githubusercontent.com/69865283/188262075-145e29be-1bea-463e-8001-41120add3402.png)

Output of the ```ls``` shows the link that we created.

![image](https://user-images.githubusercontent.com/69865283/188262219-afbce1af-e851-4d54-9cb7-936455d1a746.png)


