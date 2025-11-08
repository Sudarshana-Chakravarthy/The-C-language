# Anatomy Of C Program

- C language can be thought of recipes and sub recipes. It means we group instructions together and some of the instructions can also call other group of instructions. This is why C is called a **funcional programing Language**.

- We usually start a C program with a function. The function **`main`** is usually where the execution starts.

- Here main has  curly braces, which means anything between those braces are a bunch of instructions which can be attributed to the function main. All instructions are grouped in a function.

- the fuction has a return type. In below example we have used **`void`** return type which means it returns nothing. We can have others such as `char`, `int`, etc.

```C
void main() {


}
```

# Compiling

- Take the text i.e. the program convert to binary or machine code. This conversion from text to 0's and 1's is called compiling. Compiling has different stages. **`gcc`** is a compiler used widely.

- To compile a program we use gcc command followed by the file name.

	**`gcc main.c`**

- After we compile we get another file called `a.out`. gcc takes main.c and generates a binary/machine code. That machine code is a.out, we get .out files in **Linux and Mac machines**.

- To execute the program we use the command **`./a.out`**. Here `./` is just pointing to the current directory and `a.out` is the machine code file.

- As there is no instructions inside the function we did not have any output.

```C
#include <stdio.h>

void main() {

	printf("Hello, World!\n");
}
```

- Line 1 of the program is used to include standard library. For printf to work we need the library. If it has `< >` then it looks inside the standard installation location. **`#include`** is a directive, it tells the compiler to look for the stdio library and include that code in binary.

-`printf` functions knows how to print characters on a terminal.

- Any line of code or expression ends with `;`. We can give inputs inside the common brackets.
