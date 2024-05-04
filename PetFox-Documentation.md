# General:
* Code grouping is bracket based
* Strings are denoted by single quotes only (double quotes do not exist)
* Numbers can be integers or floats

---

# Defining & Modifying Variables:
 To create variables, no keyword is necessary. Simply list the variable identifier followed by a singular equal sign for assignment, and then list desired initial value. Creating strings works the same way but the value will be wrapped in **single quotes**: <br>
```js
num = 17 
string = 'Hello Everyone'
```
<br>
To modify the value of a variable, simply state the variable name, a singular equal sign for reassignment, and finally the new value: <br>

```
num = 24
num = num + 5
```

---

# Defining & Calling a Function:
Creating a function in the PetFox language is done with the keyword glorp followed by the function name and a pair or parenthesis containing optional function parameters. To call a function use the name of the function followed by a pair of parenthesis and include the parameters comma separated if needed. <br>
### Example:
```
florp message(){
    plitz('A message for you')
}

florp add(num1, num2){
    return num1 + num2
}

message()
add(1,2)
```
### Result:
```
A message for you
3
```

---

# Conditionals

---

# Loops

---
















# Comments:
To leave an inline comment, use the // notation. <br>
### Example:
```
*Some Code*
//inline comment that will be ingored
*Some more Code*
```