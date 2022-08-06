## Hashing

To hash the file or strings

```sha256sum <filename>``` - to check the hash of the file content

```echo <YOUR_STRING> | sha256sum``` - to hash the string you like

_Available hashing algorithmns_

![image](https://user-images.githubusercontent.com/69865283/180693729-142d36da-5e14-493b-8a5c-b2d0e7b60d9d.png)

![image](https://user-images.githubusercontent.com/69865283/180693981-4ba4f068-31b3-4d60-a0bf-08d172ff6ccd.png)

## function

```function name { COMMANDS ; } or name () { COMMANDS ; }```

Define the function before you use it. i.e. Need to declare the function earlier in the script and we can call them later in the script

```
# Way 1
function echoer { # here the space is important between the fucntion name and {
    echo "Its me echoer"
}

echoer # function calling

# Way 2
logger(){ # here the space is not mandatory since we have ()
    echo "Its me logger"
}

logger

# Accepting arguments

accept_args(){
    echo "$@"
}

accept_args "Accept args function call" "Multiple args"
```

## readonly

Mark each NAME as read-only; the values of these NAMEs may not be changed by subsequent assignment.

```readonly ONLY_TO_READ="Read my content"```

![image](https://user-images.githubusercontent.com/69865283/181586870-9c4f6e3a-83ba-4580-a1fe-f718c1e73d51.png)


## getopts

```getopts```  Parse option arguments.


```
getopts optstring name [arg]
```

![image](https://user-images.githubusercontent.com/69865283/182648560-5ad62634-9351-4276-8052-610196672609.png)


_Getopts_ is used by shell procedures to parse positional parameters as options.

_OPTSTRING_ contains the option letters to be recognized; **if a letter is followed by a colon, the option is expected to have an argument, which should be separated from it by white space**.

The argument of the optional flag is set to the SHELL varibale **OPTARG**

Sample script:

![image](https://user-images.githubusercontent.com/69865283/182649117-dac3409d-f48d-4c98-89cb-d37a8d4040a0.png)



## Scheduling Jobs

### at

We will be using the ```at``` package for this. We have to install this before using it.

```at```      executes commands at a specified time.

```atq```     lists the user's pending jobs, unless the user is the superuser; in that case, everybody's jobs are listed.  The format of the output
               lines (one for each job) is: Job number, date, hour, queue, and username.

```atrm <job_id>```    deletes jobs, identified by their job number.

**at** accepts times of the form **HH:MM** to run a job at a specific time of day.  (If that time is already past, the next day is assumed.)  
You may also specify **midnight**, **noon**, or **teatime**  (4pm)  and  you  can have  a time-of-day suffixed with **AM** or **PM** for running in the morning or the evening.  

You can also say what day the job will be run, by giving a date in the form **month-name day** with an optional year, or giving a date of the form **MMDD[CC]YY, MM/DD/[CC]YY, DD.MM.[CC]YY  or  [CC]YY-MM-DD**.

Example:

```at TIME -f <file>```


![image](https://user-images.githubusercontent.com/69865283/182402428-bcac2b80-d323-43dc-b1eb-0487b28ae493.png)


For  example, to run a job at 4pm three days from now, you would do at 4pm + 3 days, to run a job at 10:00am on July 31, you would do ```at 10am Jul 31``` and to run a job at 1am tomorrow, you would do ```at 1am tomorrow```.

If you specify a job to absolutely run at a specific time and date in the past, the job will run as soon as possible.  For example, if it  is 8pm and you do a at 6pm today, it will run more likely at 8:05pm.

### cron

```cron``` - daemon to execute scheduled commands


```
cron [-f] [-L loglevel]
```

* -f      Stay in foreground mode, don't daemonize.
* -L loglevel
               Tell cron what to log about jobs (errors are logged regardless of this value) as the sum of the following values:

                   1      will log the start of all cron jobs

                   2      will log the end of all cron jobs

                   4      will log all failed jobs (exit status != 0)

                   8      will log the process number of all cron jobs



Use the crontab to edit the cron file where we will schedule the job.

```crontab``` - maintain crontab files for individual users

**m h  dom mon dow   command** - _minute hour day-of-month month day-of-week_

```
# Example of job definition:
# .---------------- minute (0 - 59)
# |  .------------- hour (0 - 23)
# |  |  .---------- day of month (1 - 31)
# |  |  |  .------- month (1 - 12) OR jan,feb,mar,apr ...
# |  |  |  |  .---- day of week (0 - 6) (Sunday=0 or 7) OR sun,mon,tue,wed,thu,fri,sat
# |  |  |  |  |
# *  *  *  *  * user-name command to be executed
```


## Data Processing

### cut

```cut``` - remove sections from each line of files

Print selected parts of lines from each FILE to standard output.

**-b** select only these bytes

**-c** select only these characters

**-d** use DELIM instead of TAB for field delimiter

Using ```-c``` give the position of the character. 

Examples:

```-c <POSITION>```

```-c <START_POSITION>-<END_POSITION>```

```-c <START_POSITION>-``` start from the given poistion to the line end

```-c -<END_POSITION>``` start from the beginning of the line and end at the given END_POSITION

![image](https://user-images.githubusercontent.com/69865283/183098706-6484f34b-0cb2-4c3b-a17c-0a4c402f22a8.png)

![image](https://user-images.githubusercontent.com/69865283/183099555-1091b2db-eb0d-4e9c-8a0c-1183631ea654.png)


```-f``` option is used to cut the LIST (array separated by tab default)

```-f 1``` first element of the array

![image](https://user-images.githubusercontent.com/69865283/183101222-61b89f61-8703-4bc5-abe9-4d80d649b4bd.png)


```-d '<DELIM>'``` use DELIM instead of TAB for field delimiter (should be used along with the -f option to cut the fields with the DELIM we need)

![image](https://user-images.githubusercontent.com/69865283/183101910-39a89be8-57ca-4d1f-b75f-9b36672f8853.png)


### awk

```awk``` - pattern scanning and text processing language

```-F value```       sets the field separator, FS, to value. By default the FS is spaces (any whitespace)

example:

```awk '{print $1,$2}' filename``` - prints the First and second field of the line by using the default FS(any whitespaces)

![image](https://user-images.githubusercontent.com/69865283/183111737-0b7d4b93-9418-4e66-b936-c66bfef899d3.png)

Using custom FS

```awk -F '<FS>' '{print $1,$2}' filename```

![image](https://user-images.githubusercontent.com/69865283/183111930-665578d5-b6f0-46e7-9443-ef9d26ccc9cc.png)

Output Field Separators (like Python print without +)

![image](https://user-images.githubusercontent.com/69865283/183113357-d0d31a65-4e98-4e2a-9487-f439ebcfc213.png)


Issue in the cut that ```awk``` solves

- irregular field separation

![image](https://user-images.githubusercontent.com/69865283/183107412-23168e41-bf9f-43d1-bdce-291d7ec37ef3.png)

- Character as the FS

![image](https://user-images.githubusercontent.com/69865283/183112750-52dcda56-16d0-4981-8908-353b0f1c75ad.png)


## sort

```sort``` - sort lines of text files

```-b``` ignore leading blanks

```-f``` ignore cases

```-r``` reverse the result of comparisons

![image](https://user-images.githubusercontent.com/69865283/183243189-fbb38896-bc36-4148-b33d-114513490f52.png)

```-n``` to sort the numbers (numeric values)

![image](https://user-images.githubusercontent.com/69865283/183243379-5d203776-4473-40a8-81b7-de50d205c9b1.png)

```-h``` to sort the Human readable values.

![image](https://user-images.githubusercontent.com/69865283/183243586-9d9cbf60-ae99-4b27-9248-7bf98e2ee3f6.png)

## uniq

```uniq``` - report or omit repeated lines

**-c** count the occurance

![image](https://user-images.githubusercontent.com/69865283/183243777-1761627a-a8f6-413b-8581-cd637b443d97.png)

**uniq works only with the input that is sorted. Since the uniq compares the current line with the next line so the input should be sorted**

Same exampel without ```sort```

![image](https://user-images.githubusercontent.com/69865283/183243813-35dc9fef-225d-4e72-aaea-0180348ec0ae.png)




## Pipelines

See this topic in the ```man bash``` cmd

## Lists

See this topic in the ```man bash``` cmd

## Pattern Matching

See this topic in the ```man bash``` cmd

