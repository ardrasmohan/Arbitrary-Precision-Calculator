# Arbitrary-Precision-Calculator
Implementation of an Arbitrary Precision Calculator in C using Doubly Linked Lists to perform addition, subtraction, multiplication, and division on large integers.

## Overview

The Arbitrary Precision Calculator (APC) is a C-based project that performs arithmetic operations on large integers using **Doubly Linked Lists**.

Unlike conventional arithmetic operations that are limited by the storage capacity of built-in integer data types, this project represents numbers digit by digit using dynamically allocated linked-list nodes.

The project supports four basic arithmetic operations:

- Addition
- Subtraction
- Multiplication
- Division

## Features

- Performs arithmetic operations on large integer operands.
- Uses a Doubly Linked List to store individual digits.
- Supports addition with carry propagation.
- Supports subtraction with borrow handling.
- Implements multiplication using partial products.
- Implements division using repeated subtraction.
- Handles division-by-zero input.
- Uses dynamic memory allocation for linked-list nodes.
- Uses a Makefile to simplify compilation.

## Technologies Used

- **Programming Language:** C
- **Data Structure:** Doubly Linked List
- **Concepts:** Dynamic Memory Allocation, Pointers, Structures, Functions, Carry and Borrow Operations
- **Build Tool:** GCC and Makefile

## Project Structure

```text
Arbitrary-Precision-Calculator/
│
├── main.c
├── apc.c
├── apc.h
├── addition.c
├── subtraction.c
├── multiplication.c
├── division.c
├── makefile
└── README.md
```

## Implementation

### 1. Doubly Linked List

Each digit of the input number is stored in an individual node.

Each node contains:
- `data` – Stores an individual digit.
- `prev` – Points to the previous node.
- `next` – Points to the next node.

The numbers are stored from left to right, with the most significant digit at the head and the least significant digit at the tail.

### 2. Addition

- Traverses both linked lists from the tail.
- Adds corresponding digits along with the carry.
- Stores the result using a new linked list.
- Continues until all digits and carry are processed.

### 3. Subtraction

- Compares the two operands.
- Traverses the linked lists from the tail.
- Performs digit-by-digit subtraction.
- Handles borrowing when required.

### 4. Multiplication

- Multiplies each digit of the second operand with the first operand.
- Generates partial products.
- Uses positional shifting by appending zeros.
- Adds the partial products to obtain the final result.

### 5. Division

- Processes the dividend digit by digit.
- Builds an intermediate number.
- Uses repeated subtraction to calculate each quotient digit.
- Stores the quotient in a result linked list.

## Compilation

Compile the project using the Makefile:

```bash
make
```

Alternatively, compile manually:

```bash
gcc main.c apc.c addition.c subtraction.c multiplication.c division.c -o apc
```

## Execution

Run the executable using the following command format:

```bash
./a.out operand1 operator operand2
```

If you compile manually using `-o apc`, use:

```bash
./apc operand1 operator operand2
```

## Sample Execution

**Addition**

```bash
./a.out 123456789 + 987654321
```

Output:

```text
1111111110
```

**Subtraction**

```bash
./a.out 5000 - 2500
```

Output:

```text
2500
```

**Multiplication**

```bash
./a.out 12345 x 10
```

Output:

```text
123450
```

**Division**

```bash
./a.out 1000 / 10
```

Output:

```text
100
```

**Division by Zero**

```bash
./a.out 100 / 0
```

Output:

```text
Division by zero is not possible
```

## Learning Outcomes

- Understanding the practical implementation of Doubly Linked Lists.
- Applying data structures to solve arithmetic problems.
- Understanding carry and borrow propagation.
- Working with dynamic memory allocation.
- Improving problem-solving and logical thinking in C.
- Understanding how large numbers can be processed without relying on standard integer arithmetic.

## Limitations

- The current implementation is designed for non-negative integer operands.
- Floating-point arithmetic is not supported.
- Negative-number handling is not implemented.
- Subtraction returns the magnitude of the difference rather than a signed negative result.

## Author

**Ardra S Mohan**

B.Tech – Electrical and Electronics Engineering

## License

This project is intended for educational purposes and for understanding the implementation of data structures in C.
