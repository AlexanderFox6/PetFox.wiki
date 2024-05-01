### Tokens:
    NUMBER                    0-7 (base 8)
    PLUS                      +
    MINUS                     -
    TIMES                     *
    DIVIDE                    /
    LPAREN                    (
    RPAREN                    )
    OCTAL_NUMBER              used to convert a non base 8 num to base 8
    KEYWORD                   ilf|elz|whilk etc.
    NEWLINE                   \n
    COMMENT                   //
    STRING        
    GREATER_THAN              >
    LESS_THAN                 <
    GREATER_THAN_EQUAL        >=
    LESS_THAN_EQUAL           <=
    EQUAL_TO                  ==
    NOT_EQUAL_TO              !=
    AND                       &&
    OR                        ||
    NOT                       !
    LCURLY                    {
    RCURLY                    }
    SEMICOLON                 ;
    COMMA                     ,
    DOT                       .
    COLON                     : 
    CARET                     ^
    FORWARD_SLASH             /
    PLUS_EQUALS               +=
    MINUS_EQUALS              -=
    TIMES_EQUALS              *=
    DIVIDE_EQUALS             /=
    MODULO_EQUALS             %=
    CARET_EQUALS              ^=
    INCREMENT                 ++
    DECREMENT                 --

### Keywords:
    PLITZ                # 'print' keyword
    IDENTIFIER           # identifier token
    ILF                  # 'if' keyword
    ELZ                  # 'else' keyword
    WHILK                # 'while' keyword
    FRZ                  # 'for' keyword
    RETURN               # 'return' keyword
    ELIL                 # 'elif' keyword
    FLORP                # 'function' keyword
    statements           # 'statements' keyword

    The keyword, glorp, is used for function definitions



### Example Usage:
```
  florp my_function(a, b){
    a = 5
    b = 144
    s = 'hello'
    plitz(s)
    if a == 5:
        a = a + 1
    elz:
        b - 2
        a = 0
    return a
  }
```   
    The first 10 lines of output from our tokens program are: 
        LexToken(KEYWORD,'glorp',2,1)
        LexToken(IDENTIFIER,'my_function',2,7)
        LexToken(LPAREN,'(',2,18)
        LexToken(IDENTIFIER,'a',2,19)
        LexToken(SEPARATOR,',',2,20)
        LexToken(IDENTIFIER,'b',2,22)
        LexToken(RPAREN,')',2,23)
        LexToken(SEPARATOR,':',2,24)
        LexToken(KEYWORD,'pet',3,30)
        LexToken(IDENTIFIER,'x',3,34)
