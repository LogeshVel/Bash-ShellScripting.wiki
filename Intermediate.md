## [[

[[ is a shell keyword



![image](https://user-images.githubusercontent.com/69865283/180643725-1436661a-be71-4136-b622-c2cccfdccf38.png)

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

