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

Using conditional statements in PetFox requires the use of the ilf (if in most other languages) keyword, and supports different forms of conditionals including open ilfs:
```
ilf(1<2){
*do something*
}
ilf(2<3){
*do something*
}
ilf(5<1){
*do something*
}

```
Normal paired ilf elz (else):
```
ilf(2<3){
*do something*
}elz{
*do something else*
}
```
ilf, elil (normally elif or else if), elz:
```
ilf(5<3){
*do something*
}elil(3<5){
*do another thing*
}elz{
*do something else*
}
```

Nested conditionals:
```
ilf(1<2){
   ilf(2<3){
      ilf(5<1){
         *do something*
      }
   }
}

```
---

# Loops

PetFox supports For loops and While loops. However, PetFox uses the frz and whilk keywords rather than the traditional for and while.

## Frz Loops

Frz loops follow a similar format to that of Java going frz keyword, left parenthesis, variable assignment, semi colon, condition, semi colon, increment, right parenthesis, followed by curly brackets with executable code within.
ex:
```
frz(i=0; i < 5; i++){
   *some code*
}
```
and nested loops:
```
frz(i=0; i < 5; i++){
   frz(j=0; j < 3; j++){
      *some code*
   }
}
```

## Whilk Loops

Whilk loops follow a similar format to that of other languages going whilk keyword, left parenthesis, conditoin, right parenthesis, followed by curly brackets with executable code within.
ex:
```
whilk(i < 5){
   i++
   *some code*
}
```
and nested loops:
```
whilk(i < 5){
   whilk(j < 3){
      j++
      *some code*
   }
   i++
}
```
---
















# Comments:
To leave an inline comment, use the // notation. <br>
### Example:
```
*Some Code*
//inline comment that will be ingored
*Some more Code*
```