# Arbitrary Precision Calculator (APC) in C

## Project Overview

The Arbitrary Precision Calculator (APC) is a command-line calculator developed using the C programming language and Doubly Linked Lists (DLL).

It performs arithmetic operations on large integers that exceed the range of standard C integer data types.

Each digit is stored in an individual node of a doubly linked list, allowing calculations on numbers of arbitrary length.

## Features

- Addition (`+`)
- Subtraction (`-`)
- Multiplication (`x` or `*`)
- Division (`/`)
- Supports positive and negative integers
- Handles leading zeros
- Validates input numbers
- Handles division-by-zero errors
- Supports large integer calculations
- Uses dynamic memory allocation

## Technologies Used

- Programming Language: C
- Data Structure: Doubly Linked List
- Compiler: GCC
- Operating Environment: Linux / Ubuntu

## Project Structure

```text
APC-Arbitrary-Precision-Calculator/
│
├── apc.h
├── main.c
├── insert.c
├── insert_first.c
├── print.c
├── addition.c
├── subtraction.c
├── multiplication.c
├── division.c
└── README.md
```

## Compilation

Compile the project using GCC:

```bash
gcc main.c insert.c insert_first.c print.c addition.c subtraction.c multiplication.c division.c -o APC.out
```

## Execution

Run the executable using the following format:

```bash
./APC.out operand1 operator operand2
```

## Examples

### Addition

```bash
./APC.out 123456789 + 987654321
```

Output:

```text
1111111110
```

### Subtraction

```bash
./APC.out 1234 - 123
```

Output:

```text
1111
```

### Multiplication

```bash
./APC.out 1234 x 123
```

Output:

```text
151782
```

### Division

```bash
./APC.out 1234 / 123
```

Output:

```text
10
```

### Negative Numbers

```bash
./APC.out -1234 + 123
```

Output:

```text
-1111
```

## Error Handling

The program handles:

- Invalid numeric inputs
- Division by zero
- Incorrect command-line arguments

Example:

```bash
./APC.out 1234 / 0
```

Output:

```text
Error: Division by zero
```

## Concepts Implemented

- Doubly Linked Lists
- Dynamic Memory Allocation
- Pointer Manipulation
- Command-Line Arguments
- Arithmetic Algorithms
- Modular Programming
- Input Validation
- Memory Management

## Learning Outcome

This project demonstrates how large integer arithmetic can be implemented in C without relying on built-in integer limits. It also provides practical experience with linked lists, pointers, dynamic memory allocation, and algorithm implementation.

## Author

Developed as a C programming project.
