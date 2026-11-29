 Operating Systems - Assignment 2

 Project Description

This project contains code examples from Lab 5. It demonstrates process creation, linking multiple C files, and loading a program.

 Files

process_creation.c: Creates a child process using fork().
file1.c: Contains the `hello()` function.
file2.c: Calls the `hello()` function.
simple_program.c: A simple C program.
makefile: Compiles all the C examples.
answers.txt: Contains the explanations and answers.

Requirements

- Ubuntu or another Linux distribution
- GCC compiler
- Make

Compile

Open the terminal in the project folder and run:

make

 Run


./process_creation
./output_program
./simple_program


 Check Shared Libraries


ldd simple_program

Clean Generated Programs

make clean


Author

Operating Systems - Assignment 2
