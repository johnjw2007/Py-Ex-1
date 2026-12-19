# 19AI301 – Python Programming

# Experiment 1 – Basic Python Concepts

# Ex.No: 1(A)

Formulate a Python program to evaluate Boolean expressions using logical operators.

# Date: 19.12.2026

# Aim:
To write a Python program to evaluate Boolean expressions using logical operators such as AND, OR and NOT and display the results.

# Algorithm:

### Step 1:
Start.

### Step 2:
Declare two Boolean variables `a` and `b` and initialize them with `True` and `False`.

### Step 3:
Perform the logical AND operation using `a and b`.

### Step 4:
Perform the logical OR operation using `a or b`.

### Step 5:
Perform the logical NOT operation using `not a`.

### Step 6:
Display the results of all three Boolean expressions.

### Step 7:
Stop.

# Program:

```python
a = True
b = False

print("AND:", a and b)
print("OR:", a or b)
print("NOT:", not a)
```

# Output:

```text
AND: False
OR: True
NOT: False
```

# Result:
Thus, the Python program to evaluate Boolean expressions using logical operators was implemented and executed successfully.

---

# Ex.No: 1(B)

Develop a Python program to declare and display a character literal.

# Date:

# Aim:
To write a Python program to declare a character literal and display its value and data type.

# Algorithm:

### Step 1:
Start.

### Step 2:
Declare a variable `ch` and assign a single character to it.

### Step 3:
Use the `print()` function to display the character.

### Step 4:
Use the `type()` function to identify and display the data type of the variable.

### Step 5:
Stop.

# Program:

```python
ch = 'A'

print("Character:", ch)
print("Data Type:", type(ch))
```

# Output:

```text
Character: A
Data Type: <class 'str'>
```

# Result:
Thus, the Python program to declare and display a character literal was implemented and executed successfully.

---

# Ex.No: 1(C)

Formulate a Python program to create a complex number and display its real and imaginary parts.

# Date:

# Aim:
To write a Python program to create a complex number and display its real and imaginary parts.

# Algorithm:

### Step 1:
Start.

### Step 2:
Declare a variable `num` and initialize it with a complex number.

### Step 3:
Use the `real` attribute to access the real part of the complex number.

### Step 4:
Use the `imag` attribute to access the imaginary part of the complex number.

### Step 5:
Display the complex number, its real part and its imaginary part.

### Step 6:
Stop.

# Program:

```python
num = 5 + 3j

print("Complex Number:", num)
print("Real Part:", num.real)
print("Imaginary Part:", num.imag)
```

# Output:

```text
Complex Number: (5+3j)
Real Part: 5.0
Imaginary Part: 3.0
```

# Result:
Thus, the Python program to create a complex number and display its real and imaginary parts was implemented and executed successfully.

---

# Ex.No: 1(D)

Develop a Python program to read a string from the user and display it.

# Date:

# Aim:
To write a Python program to read a string from the user and print the entered string.

# Algorithm:

### Step 1:
Start.

### Step 2:
Declare a string variable `name`.

### Step 3:
Read a string from the user using the `input()` function.

### Step 4:
Store the entered string in the variable `name`.

### Step 5:
Display the entered string using the `print()` function.

### Step 6:
Stop.

# Program:

```python
name = input("Enter a string: ")

print("Entered String:", name)
```

# Output:

```text
Enter a string: Python
Entered String: Python
```

# Result:
Thus, the Python program to read and print a string was implemented and executed successfully.

---

# Ex.No: 1(E)

Formulate a Python program to check whether a given number is even or odd using conditional statements.

# Date:

# Aim:
To write a Python program to check whether a given number is even or odd using if-else conditional statements.

# Algorithm:

### Step 1:
Start.

### Step 2:
Declare an integer variable `num`.

### Step 3:
Read a number from the user using the `input()` function and convert it into an integer using `int()`.

### Step 4:
Check whether the number is divisible by 2 using the modulus operator `%`.

### Step 5:
If the remainder is equal to zero, display the message "Even Number".

### Step 6:
Otherwise, display the message "Odd Number".

### Step 7:
Stop.

# Program:

```python
num = int(input("Enter a number: "))

if num % 2 == 0:
    print("Even Number")
else:
    print("Odd Number")
```

# Output:

```text
Enter a number: 10
Even Number
```

# Result:
Thus, the Python program to check whether a given number is even or odd was implemented and executed successfully.
