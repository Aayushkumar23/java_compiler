# 🚀 Java 17 Compiler

This repository contains the course project for CS335, implementing a Java 17 Compiler from scratch.

The compiler is developed in C++ using Flex and Bison for lexical and syntax analysis. It generates x86-64 assembly code and has been tested on Fedora 34 with GCC 12.2.1.

For detailed documentation, refer to:
task4/doc/task4_doc.pdf

---

## ✨ Features

The compiler supports:

* All primitive data types
* Multidimensional arrays
* Basic operators:

  * Arithmetic
  * Increment/Decrement
  * Relational
  * Bitwise
* Control flow statements:

  * if-else
  * for
  * while
* Method calling
* Recursion
* Classes and objects
* Static methods and variables

Note:
System.out.println() is included only for testing I/O and is not a fully supported library feature.

---

## ⚙️ Installation & Execution

Follow these steps to compile and run:

cd task4/src
make
cd ..

./a.out --input ./path/input.java --output ./path/output

This generates:
output_3ac.txt

---

### 🔄 Convert to Assembly

cp ./path/output_3ac.txt ./outputs/proc.txt
python3 ./to86.py > asm.s

---

### 🛠 Compile Assembly

gcc asm.s -o asm.out
./asm.out

---

## 🧪 Testing

An automated testing script is provided for bulk execution.

### Steps:

cd milestone4
python3 compiler.py

---

### 📂 Test Structure

Test files:
./tests/test1.java to test10.java

Generated outputs:

* Symbol tables → ./outputs/[1-10]_symtable.csv
* 3AC → ./outputs/[1-10]_3ac.txt
* Assembly → ./outputs/asm[1-10].s
* Executables → ./outputs/asm[1-10].out

---

### ⚙️ Customization

* Change number of test cases:
  compiler.py (line 10)
  run.py (line 5)

* Ensure test naming format:
  ./tests/test[1-10].java

---

## 📌 Summary

This project demonstrates:

* Compiler design fundamentals
* Parsing using Flex & Bison
* Intermediate code generation (3AC)
* Assembly code generation (x86-64)
