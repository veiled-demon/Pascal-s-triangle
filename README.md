# Pascal's Triangle Generator

A simple C program that generates and prints Pascal's Triangle based on the number of rows specified by the user. 

## Description
This program demonstrates the use of nested `for` loops to format and calculate mathematical sequences. Instead of using arrays to store previous rows, it calculates each number on the fly using the mathematical formula for combinations: `val = val * (i - j + 1) / j`. 

## Features
* **Dynamic Sizing:** Generates the triangle up to the user's specified number of rows.
* **Mathematical Calculation:** Uses a space-efficient algorithm (no arrays) to compute values.
* **Clean Formatting:** Uses spaces and the `%4d` format specifier to keep the numbers aligned in a pyramid shape.

## How to Compile and Run

1. Save the code in a file named `main.c`.
2. Open your terminal or command prompt.
3. Compile the code using a standard C compiler (like GCC):
   ```bash
   gcc main.c -o pascal
