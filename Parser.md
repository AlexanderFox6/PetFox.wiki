# Grammar Rules:
---
## Basic Arithmetic

* Addition: expression : expression PLUS term
* Subtraction: expression : expression MINUS term
* Multiplication: term : term TIMES factor
* Division: term : term DIVIDE factor

---
## Comparison Operators

* Greater Than: expression : expression GREATER_THAN term
* Greater Than or Equal: expression : expression GREATER_THAN_EQUAL term
* Less Than: expression : expression LESS_THAN term
* Less Than or Equal: expression : expression LESS_THAN_EQUAL term
* Equal To: expression : expression EQUAL_TO term
* Not Equal To: expression : expression NOT_EQUAL_TO term

---
## Logical Operations

* Logical AND: expression : expression AND expression
* Logical OR: expression : expression OR expression
* Logical NOT: expression : NOT expression

---
## Control Structures
 
* If-Else:
```
expression : ILF LPAREN expression RPAREN LCURLY expression RCURLY ELZ LCURLY expression RCURLY
expression : ILF LPAREN expression AND expression RPAREN LCURLY expression RCURLY ELZ LCURLY expression RCURLY
expression : ILF LPAREN expression OR expression RPAREN LCURLY expression RCURLY ELZ LCURLY expression RCURLY
```
* While Loop:
```
expression : WHILK LPAREN expression RPAREN LCURLY multiline_code RCURLY
```
*For Loop:
```
expression : FRZ LPAREN IDENTIFIER ASSIGN expression SEMICOLON expression SEMICOLON expression RPAREN LCURLY multiline_code RCURLY

```

---
## Function and Identifier Handling

* Function Definition: expression : FLORP IDENTIFIER LPAREN parameter_list RPAREN LCURLY statement RCURLY
* Function Call: expression : IDENTIFIER LPAREN function_call_args RPAREN
* Identifier Handling: expression : IDENTIFIER ASSIGN expression

---
## Miscellaneous

* Parentheses for Grouping: factor : LPAREN expression RPAREN
* Handling Numbers and Identifiers:
* Number: factor : NUMBER
* Identifier: factor : IDENTIFIER

---
## Error Handling

* Syntax Error: Syntax error in input! (Error handling for parsing issues)
---

# BNF

### Start Symbol
<start> ::= <expression>

### Expressions
<expression> ::= <expression> '+' <term>
               | <expression> '-' <term>
               | <term>

### Terms
<term> ::= <term> '*' <factor>
         | <term> '/' <factor>
         | <factor>

### Factors
<factor> ::= <number>
           | '(' <expression> ')'
           | <identifier>
           | <expression> '>' <term>
           | <expression> '>=' <term>
           | <expression> '<' <term>
           | <for-loop>
           | <while-loop>
           | <if-else>
           | <if>
           | <function-call>
           | <print>
           | <return>
           | <increment>
           | <decrement>
           | <assignment>
           | <octal-number>

### For-Loop
<for-loop> ::= 'frz' '(' <identifier> '=' <expression> ';' <expression> ';' <expression> ')' '{' <multiline-code> '}'
            | 'frz' '(' <identifier> '=' <expression> ';' <expression> ';' <expression> ')' '{' <code-block> '}'
            | 'frz' '(' <identifier> '=' <expression> ';' <expression> ';' <expression> ')' '{' '}'
            | 'frz' '(' <identifier> '=' <expression> ';' <expression> ';' <expression> ')' '{' <multiline-code> '}' <code-block>

### While-Loop
<while-loop> ::= 'whilk' '(' <expression> ')' '{' <multiline-code> '}'
               | 'whilk' '(' <expression> ')' '{' <multiline-code> '}' NEWLINE

### Multiline Code
<multiline-code> ::= <expression>
                    | <expression> NEWLINE <multiline-code>
                    | empty

### If and If-Else
<if> ::= 'ilf' '(' <expression> ')' '{' <expression> '}'
       | 'ilf' '(' <expression> '&&' <expression> ')' '{' <expression> '}'
       | 'ilf' '(' <expression> '||' <expression> ')' '{' <expression> '}'

<if-else> ::= 'ilf' '(' <expression> ')' '{' <expression> '}' 'elz' '{' <expression> '}'
            | 'ilf' '(' <expression> '&&' <expression> ')' '{' <expression> '}' 'elz' '{' <expression> '}'
            | 'ilf' '(' <expression> '||' <expression> ')' '{' <expression> '}' 'elz' '{' <expression> '}'

### Function Calls and Definitions
<function-call> ::= 'florp_call' <identifier> '(' <function-call-args> ')'

<function-call-args> ::= <expression> ',' <function-call-args>
                        | <expression>

<function> ::= 'florp' <identifier> '(' <parameter-list> ')' '{' <expression> '}'
             | 'florp' <identifier> '(' <parameter-list> ')' '{' <statement> '}'

### Parameters
<parameter-list> ::= <identifier> ',' <parameter-list>
                    | <identifier>
                    | empty

### Other Constructs
<print> ::= 'plitz' '(' <expression> ')' <multiline-code>
          | 'plitz' '(' <string> ')' <multiline-code>

<return> ::= 'return' <expression>

<increment> ::= <identifier> '++'

<decrement> ::= <identifier> '--'

<assignment> ::= <identifier> '=' <expression> <multiline-code>

<octal-number> ::= OCTAL_NUMBER

<statement> ::= <expression>
              | ASSIGN
              | empty

<expression-newline> ::= NEWLINE <expression>

<expression-newline-empty> ::= NEWLINE

<expression-empty> ::= empty

<empty> ::=

