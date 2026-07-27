# Mini C Preprocessor

## Overview

Mini C Preprocessor is a custom implementation of a C preprocessor developed in C. It accepts a C source file as input and generates an extended source file (`.i`) by performing essential preprocessing tasks such as comment removal, header file inclusion, and macro substitution.

---

## Features

- Removes single-line (`//`) and multi-line (`/* */`) comments.
- Processes `#include` directives by inserting the contents of header files.
- Performs macro substitution using `#define`.
- Generates an extended source (`.i`) file.
- Modular implementation using multiple source files.
- Build automation using Makefile.

---

## Project Structure

```
Mini-C-Preprocessor/
│── header.h
│── header_file.c
│── macro_replace.c
│── remove_comments.c
│── project.c
│── vamshi.c
│── Makefile
└── README.md
```

---

## Build

```bash
make
```

---

## Run

```bash
./myPreprocessor inputfile.c
```

---

## Example

Input:

```bash
./myPreprocessor sample.c
```

Output:

```text
sample.i
```

---

## Technologies Used

- C Programming
- GCC Compiler
- Makefile
- File Handling
- C Preprocessor Directives

---

## Author

**Madhu Vamshi**
