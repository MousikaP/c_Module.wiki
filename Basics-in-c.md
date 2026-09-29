
# Low Level Language vs High Level Language

** Low Level Language** ---
+ Machine Language ---(0's and 1's)  
Easy to compile
drawback is machine dependent and not understand by humans

+ Assembly Language (Add,Mov,Sub..etc)
Assembler is used to convert machine code
easy to understand by human 
drawback is machine dependent

** High Level Language**
++ c,c++,java,python,.net
very easy to  understand by humans
machine independent

**# Language Transulator**
Three are three Language Transulator
++ Assembler
++ Compiler
high level language to **compiler **to object code/ machine code
-- complete code compile at one time
-- time to execute is very less
-- at last only list of errors will be shown
-- debugging (finding errors is difficult)
++ interpreter
 high level language to **interpreter**to output(no seperate object code file will be created)
-- it is slower 
-- execute line by line
-- after executing one line the error will be shown
-- debugging (finding errors is easy)
# Feature of c
1.High Level Program
2.It is small language(only 32 keywords)
3.It is a core Language(as many other programs are depends on c Language)
4.Portable(not dependent on machine)
5.More built-in programs and operators are written (for complex problem we can write directly)
6.It is as Structured Language/Modular Program
7.It Supports use of pointers(directly access/intract with memory)
8.Extensible language(we can create our own function in libraries)
9.compilation and execution is faster
10.Port feature of Dynamic Memory allocation(we can allocate memory at run time wit malloc,calloc,realloc,free)
11.It is case censitive Language(it treats lower case letter and upper case letter differently)
12.used to develope or operate embedded system

# Structures of c Program
## 1. documentation Section
//-single line command
/*.......*/-Multi line command
## 2. Link section (Headder files)

#include<stdio.h> ---(printf-o/p,scanf-i/p)
(# -PreProcessor,stdio-standard i/p,o/p,.h extention-headder file)

#include<conio.h> --getch()
(conio-console i/p,o/p)
## 3. Definition section

#define PI 3.14159
#define max 1000

## 4. Global declaration section
`int a`
`void sum()`
`void mul()`



