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

