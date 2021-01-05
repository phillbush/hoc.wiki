# HOC(1)


## NAME

hoc - interpreter for floating point arithmetic language 

## SYNOPSIS

**hoc** [_file_] 

## DESCRIPTION

**Hoc** interprets a simple language for floating point arithmetic, at about the level of BASIC. It has C-style control flow, function definition and the usual numerical built-in functions such as cosine and logarithm. 

**Hoc** reads input from its standard input by default. If a filename is specified as argument, input is read from this file instead. If filename is **-** (a dash), input is read from standard input instead. 

**Hoc** provides no interactive command line editing features. For using those features, use a shell wrapper, such as _rlwrap_(1). 

**Hoc** input consists of _expressions_ and _statements_. Expressions are evaluated and their results printed (except assignment expressions, whose result are not printed). Statements, typically control flow statements and function or procedure definitions, produce no output unless they explicitly call _print_. Blank lines and comments (contained between # and the next newline) are ignored. 

### Expressions

An expression can be a number constant, a string literal, a variable name, a function call, or a compound expression (made of expressions and operators). An expression can be surrounded by parentheses (in order to change the precedence of its operators, for example). A sequence of expressions can be written delimited with a , (comma). Every expression has a numeric or string value; if a string value is used where a numeric value is expected, this string is first converted to number using _atof_(3). A sequence of expressions always has the value of the last expression. logical expressions have value 1.0 (true) and 0.0 (false). As in C, any nonzero value is taken to be true. 

Number constants can be expressed in the decimal notation (12.345), or in the decimal scientific notation (12.345e-67). 

String literals are strings of characters surrounded by double quotes. Backslash escapes are used to include a special character in a string. The following is a list of supported backslash escapes and the character they represent. 
* **\\\** 

  Literal backslash. 
* **\"** 

  Double quote. 
* **\\(aq** 

  Single quote. 
* **\a** 

  Alert (bell). 
* **\b** 

  Backspace. 
* **\f** 

  Form feed. 
* **\n** 

  Newline (line feed). 
* **\r** 

  Carriage return. 
* **\t** 

  Horizontal tab. 
* **\v** 

  Vertical tab. 

Variable names consist of alpha-numeric characters and the symbol \_ (underscore), but cannot begin with a number, and cannot have the same name as a statment keyword or a function. There is an exception to this rule:  the special variable . (period), which cannot be assigned to and always evaluates to the last printed value. Variables can be assigned with one of the assignment operators, but cannot be used in a non-assignment expression unless previously defined. 

Function calls consist of a function name followed by a comma-delimited list of arguments in parentheses (fun(a, b, c)). All function arguments are passed by value, including strings. A function can be nullary (have no argument), unary (have one arguments), binary (have two arguments), etc. A nullary function must be followed by an empty list of arguments (such as fun()). Some functions, called built-in functions, are already defined in hoc; they are listed bellow. 
* **deg()** 

  Returns the constant value of pi. 
* **e()** 

  Returns the constant value of the base of natural logarithms. 
* **gamma()** 

  Returns the constant value of the Euler-Mascheroni constant. 
* **phi()** 

  Returns the constant value of the golden ratio. 
* **pi()** 

  Returns the constant value of pi. 
* **rand()** 

  Returns a random value between 0 and 1. 
* **abs(x)** 

  Returns the absolute value of x. 
* **atan(x)** 

  Returns the arctangent of x. 
* **cos(x)** 

  Returns the cosine of x. 
* **exp(x)** 

  Returns the exponential of x. 
* **int(x)** 

  Returns the integer part of x, truncated towards zero. 
* **log(x)** 

  Returns the natural logarithm of x. 
* **log10(x)** 

  Returns the logarithm base 10 of x. 
* **sin(x)** 

  Returns the sin of x. 
* **sqrt(x)** 

  Returns the square root of x. 
* **atan2(y, x)** 

  Returns the angle whose tangent is y/x. 

Operators can be used to create a new expression from existing ones. An operator can be unary (use a single expression) or binary (use two expressions). The operators, in decreasing order of precedence, are listed below; operators listed together have the same precedence. All operators are binary and associate from left to right, unless explicitly stated otherwise; 
* **^** 

  (right associative) Exponentiation. 
* **! - + -- ++** 

  (unary, right associative) Logical negation, unary minus, unary plus, decrement operator, and increment operator. The decrement and increment operators have the prefix and postfix form. 
* **\* / %** 

  Multiplication, division, and modulus. 
* **+ -** 

  Addition and subtraction. 
* **\< >= \< \<=** 

  Relational operators (greater than, greater than or equal, less than, and less than or equal). 
* **== !=** 

  Equality operators (equal to, and not equal to). As is always the case with floating point numbers, equality comparisons are inherently suspect. 
* **&&** 

  Logical AND. 
* **||** 

  Logical OR. 
* **= += -= \*= /= %=** 

  (right associative) Assignment operators. They all return the result of the assignment. 
* **,** 

  Comma (used to group expressions). 

### Statements

A statement can be an expression, a compound statement, a print statement, a control flow statement, or a procedure or function definition statement. A statement must be terminated by a newline or a semi-colon. A compound statement is a list of statements enclosed in curly braces (this list can be empty). 

A print statement consists of the word **print** followed by a comma-delimited list of expressions. A print statement prints the value of each expression. 

The following is a list of control flow statements. 
* **break** 

  A break statement may appear only within an iteration statement and causes the innermost enclosing loop statement to end. 
* **continue** 

  A continue statement may appear only within a loop statement and causes control to pass to the loop-continuation portion of the innermost enclosing loop statement. 
* **for (EXPR1; EXPR2; EXPR3) STMT** 

  A for statement is a loop statement that evaluates EXPR1, and then passes control to STMT repeatedly so long as EXPR2 evaluates to nonzero (true); EXPR3 is evaluated after each iteration. EXPR1 can be omitted, in which case no expression is evaluated before the loop begins. EXPR2 can be omitted, in which case the loops runs ad infinitum. EXPR3 can be omitted, in which case no expression is evaluated after each iteration. In any case, if any expression is omitted, all semi-colons must be present. 
* **if (EXPR) STMT** 

  An if statement is a selection statement that causes the control to pass to the statement STMT if the expression EXPR is nonzero. 
* **if (EXPR1) STMT1 else (EXPR2) STMT2** 

  An if-else statement is a selection statement that causes the control to pass to the statement STMT1 if the expression EXPR1 is nonzero, or to STMT2 if EXPR1 is zero and EXPR2 is nonzero. 
* **while (EXPR) STMT** 

  A while statement is a loop statement that passes control to STMT repeatedly so long as EXPR evaluates to nonzero (true). 

Procedure and function definition statements. 
TODO. 

## EXIT STATUS


* **0** 

  Success. 
* **>0** 

  Error occurred. 

## EXAMPLES

The example below shows an interactive session of **hoc**. The output is listed indented. 


```
1+2*3
	7
angle=pi()/3
r=sin(angle)
r
	0.866025
r*2
	1.73205
```


## SEE ALSO

_bc_(1), _dc_(1) 

Brian W. Kernighan, and Rob Pike, _The UNIX Programming Environment_ , Prentice Hall, 1984. 

## HISTORY

A **hoc** utility first appeared in the book The UNIX Programming Environment by Brian Kernighan and Rob Pike. 

The following is a list of extensions of this implementation, that do not appear in the book, or appear in the book as an exercise. 
* The modulus and unary plus operators. 
* The . (period) variable, which evaluates to the last printed value. 
* Semicolons as statement terminators. 
* The rand() and the atan(y,x) built-in functions. 
* The assignment operators **+=** ,  **-=** ,  **\*=** ,  **/=** , and  **%= .** 
* The increment and decrement operators **++** and **--**. 
* Short-circuit evaluation of the logical operators **&&** and **||** (in the book, both sides of the operator are always evaluated, as it had no left-to-right evaluation or early termination). 
* The **for** control-flow statement, with expressions that can be omitted. 
* The **break** and **continue** control-flow statements. 
* Support for comments. 
* Support for expression list (list of expressions separated by comma). 
* Support for assigning strings to variables. 
* Support for converting strings to numbers. 

## BUGS

Different from the book, this implementation does not have constant values, such as PI. There are, instead, correspondent nullary functions, such as pi(). 

This implementation does not support input (yet). 

This implementation does not support function or procedure definition (yet). 
