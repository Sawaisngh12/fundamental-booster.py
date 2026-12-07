# Project: Fundamental Booster

## Interactive Personal Data Collector (Python)

An interactive command-line application that **captures, processes and displays personal information** from the user, using only fundamental Python concepts.

---

## 1. Objective

Build an application that demonstrates understanding of:

- `print()` and `input()` functions
- Data types (`str`, `int`, `float`)
- Variables
- Operators (`+`, `-`, `*`, `/`, `**`)
- Type casting
- Built-in functions `id()` and `type()`

---

## 2. Requirements

### 2.1 Detailed use of `print()` and `input()`

- Use `input()` to collect: **name, age, height, favourite number**.
- Use `print()` to display formatted information and guide the user through every step.

### 2.2 Data types, variables and operators

- Store each piece of information in a variable of an appropriate data type.
- Use arithmetic operators for calculations (e.g. birth year = current year - age).
- Use string concatenation or f-strings to build friendly output messages.

### 2.3 Type casting constructors

- `input()` always returns a string, so cast: age -> `int()`, height -> `float()`.
- Convert data to other types (e.g. float -> int for a rounded value) and **explain the conversion** in the output.

### 2.4 `id()` and `type()`

- Display the **data type** (`type()`) and **memory address** (`id()`) of each variable.
- Output a summary showing each variable's **name, value, data type and memory location**.

---

## 3. Program Flow

| Step | Section | What happens |
|------|---------|--------------|
| 1 | Welcome and Instructions | Welcome message and short description of the program |
| 2 | Collect Information | Ask for name (str), age (int), height (float), favourite number (int) |
| 3 | Data Processing | Calculate birth year etc.; print each variable's value, type and `id()` |
| 4 | Display Results | Friendly summary and messages about type conversions |
| 5 | Exit Message | Thank-you message encouraging further Python exploration |

---

## 4. Concepts Explained

### 4.1 `print()`
Displays text or values on the screen.
```python
print("Hello")
print("Name:", name)      # multiple values separated by a space
```

### 4.2 `input()`
Pauses the program, waits for the user to type, and **always returns a string**.
```python
name = input("Enter your name: ")
```

### 4.3 Variables
A named location that stores a value.
```python
name = "Asha"       # str
age = 20            # int
height = 1.65       # float
```

### 4.4 Data types

| Type | Example | Used for |
|------|---------|----------|
| `str` | `"Asha"` | name |
| `int` | `20` | age, favourite number |
| `float` | `1.65` | height |

### 4.5 Operators

| Operator | Meaning | Example |
|----------|---------|---------|
| `+` | addition / string concatenation | `"Hi " + name` |
| `-` | subtraction | `2026 - age` -> birth year |
| `*` | multiplication | `height * 100` -> cm |
| `/` | division (always returns float) | `fav / 2` |
| `**` | power | `fav ** 2` |

### 4.6 Type casting
Converting a value from one type to another.

| Cast | Example | Result |
|------|---------|--------|
| `int("20")` | string -> integer | `20` |
| `float("1.65")` | string -> float | `1.65` |
| `int(1.65)` | float -> integer (**truncates**, does not round) | `1` |
| `round(1.65)` | proper rounding | `2` |
| `str(20)` | integer -> string | `"20"` |

### 4.7 `type()` and `id()`
- `type(x)` returns the data type of `x`.
- `id(x)` returns the unique integer identifying the object's **memory address** in the current run. It will differ on every run and computer.

---
## Video Demo 
https://drive.google.com/file/d/1ZzxBqnCazcELQIJXlVZ4AyzPdWHa9cbj/view?usp=sharing
## 8. Sample Output

```
=======================================================
   WELCOME TO THE PERSONAL DATA COLLECTOR
=======================================================
Enter your name: Asha
Enter your age (whole number): 20
Enter your height in metres (e.g. 1.75): 1.65
Enter your favourite number: 7

Variable details (name | value | type | memory address):
name           | Asha       | <class 'str'>    | 140234567890
age            | 20         | <class 'int'>    | 140234567891
height         | 1.65       | <class 'float'>  | 140234567892
...
Hello, Asha! Nice to meet you.
You are 20 years old, so you were born around 2006.
```
*(Memory addresses will differ on your machine.)*

---

## 9. Common Errors

| Error | Cause | Fix |
|-------|-------|-----|
| `ValueError: invalid literal for int()` | User typed text or a decimal for age | Enter a whole number |
| `ValueError: could not convert string to float` | Height typed with text (e.g. `5 ft`) | Enter a number like `1.65` |
| Birth year off by one | Birthday not yet passed this year | Acceptable approximation for this project |

---

## 10. Possible Improvements

- Use `try/except` to handle invalid input.
- Use `datetime.date.today().year` instead of a hard-coded year.
- Add more fields (city, weight) and a BMI calculation.

---

## 11. Learning Outcomes

- Confident use of `print()` and `input()`
- Understanding of `str`, `int`, `float`
- Applying arithmetic operators
- Performing and explaining type casting
- Using `type()` and `id()` to inspect objects
