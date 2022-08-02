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


## Scheduling Jobs

We will be using the ```at``` package for this. We have to install this before using it.

```at```      executes commands at a specified time.

```atq```     lists the user's pending jobs, unless the user is the superuser; in that case, everybody's jobs are listed.  The format of the output
               lines (one for each job) is: Job number, date, hour, queue, and username.

```atrm <job_id>```    deletes jobs, identified by their job number.

Example:

```at TIME -f <file>```


![image](https://user-images.githubusercontent.com/69865283/182402428-bcac2b80-d323-43dc-b1eb-0487b28ae493.png)


## Pipelines

See this topic in the ```man bash``` cmd

## Lists

See this topic in the ```man bash``` cmd

## Pattern Matching

See this topic in the ```man bash``` cmd

