### Tokens:
    NUMBER - Floats or INtegers
    IDENTIFIER - Used for naming variables or functions
    KEYWORD - Special function in the PetFox language. for example if, pet, fox, glorp, print()
    ASSIGN - single equal sign for assignment
    MATH_OP - Mathematical operators like +, -, *, /, %
    COMPARISON_OP - Used for comparing values such as !=, ==, <, >=, etc
    LOGICAL_OP - Logical operators and, or, not
    SEPARATOR - : or , used to separate values
    STRING - Words encased in a set of single parenthesis
    LPAREN - Left Parenthesis
    RPAREN - Right Parenthesis

### Keywords:
    if
    else
    while
    for
    pet - defining variables
    fox - defining constants
    glorp - defining functions
    print
    return

    The keyword, pet, is used for creating variables
    The keyword, fox, is used for defining constants
    The keyword, glorp, is used for function definitions


### Rules:
    Keywords:
    def t_KEYWORD(t):
        r'(if|else|while|for|pet|fox|glorp|print|return)\b'
        t.type = keywords.get(t.value, 'IDENTIFIER')
        return t

    Strings:
    def t_STRING(t):
        r"'[^']*'"
        t.value = t.value[1:-1]
        return t

    Comments:
    def t_COMMENT(t):
        r"//.*"
        pass

    New Lines:
    def t_newline(t):
        r'\n+'
        t.lexer.lineno += len(t.value)

    Error Handling:
    def t_error(t):
        print(f"Illegal character '{t.value[0]}'")
        t.lexer.skip(1)

### Example Usage:
    glorp my_function(a, b):
    pet x = 5
    fox unchanging = 144
    pet s = 'hello'
    print(s)
    if x == 5:
        x = x + 1
    else:
        y - 2
        x = 0
    return x

   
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
