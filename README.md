# Simple Python Calculator

This repository contains a Python program created as part of a **Software Engineering assignment** on the **Power Learn Project** platform. The program demonstrates basic arithmetic operations (addition, subtraction, multiplication, and division) based on user-defined inputs.

---

## Program Overview

The calculator accepts two numbers (`a` and `b`) and an operator (`op`) as input. It performs the corresponding arithmetic operation and prints the result.

**Example Code:**
```python
a = 10
b = 15
op = "+"

if op == "+":
    print(f"{a} + {b} = {a + b}")
elif op == "-":
    print(f"{a} - {b} = {a - b}")
elif op == "/":
    print(f"{a} / {b} = {a / b}")
elif op == "*":
    print(f"{a} * {b} = {a * b}")
else: 
    print("invalid operation")
