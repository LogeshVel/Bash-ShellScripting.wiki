
# cut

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


# awk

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


# sort

```sort``` - sort lines of text files

```-b``` ignore leading blanks

```-f``` ignore cases

```-r``` reverse the result of comparisons

![image](https://user-images.githubusercontent.com/69865283/183243189-fbb38896-bc36-4148-b33d-114513490f52.png)

```-n``` to sort the numbers (numeric values)

![image](https://user-images.githubusercontent.com/69865283/183243379-5d203776-4473-40a8-81b7-de50d205c9b1.png)

```-h``` to sort the Human readable values.

![image](https://user-images.githubusercontent.com/69865283/183243586-9d9cbf60-ae99-4b27-9248-7bf98e2ee3f6.png)

Sort based on the field.

```-t "<FIELD_SEPARATOR>"``` to separate the fields based on the given FS

```-k <field_poisition>``` Position of the field to sort

![image](https://user-images.githubusercontent.com/69865283/183244715-7915f7c0-cf66-42b9-b68f-8def79969ddc.png)



# uniq

```uniq``` - report or omit repeated lines

**-c** count the occurance

![image](https://user-images.githubusercontent.com/69865283/183243777-1761627a-a8f6-413b-8581-cd637b443d97.png)

**uniq works only with the input that is sorted. Since the uniq compares the current line with the next line so the input should be sorted**

Same exampel without ```sort```

![image](https://user-images.githubusercontent.com/69865283/183243813-35dc9fef-225d-4e72-aaea-0180348ec0ae.png)


# wc

```wc``` - print newline, word, and byte counts for each file

**wc displays _number of lines_ , _number of words_ , _number of bytes_**


Below example:

Head by default limits the output to 10 lines.

![image](https://user-images.githubusercontent.com/69865283/183244146-23dc32ba-c35d-46c0-a892-88317f73efe0.png)


**-l** to display the lines

**-c** print the byte counts

**-m** print the character counts

**-w** print the word counts

![image](https://user-images.githubusercontent.com/69865283/183244231-c06dd7d5-13b3-4512-8be4-7f3a1898c47f.png)


# grep

```grep```  searches  for  PATTERNS in each FILE.

![image](https://user-images.githubusercontent.com/69865283/181917830-88fb4db1-0002-4928-b483-3ade23070ad4.png)

**-i** Ignore case

**-v** Invert the sense of matching, to select non-matching lines.


![image](https://user-images.githubusercontent.com/69865283/183104441-47ce37a5-9820-40d7-b674-0932df40826b.png)

**-c** print a count of matching lines 

![image](https://user-images.githubusercontent.com/69865283/183244429-536a659b-7c7c-460f-8c34-405d0d1cd9fa.png)
