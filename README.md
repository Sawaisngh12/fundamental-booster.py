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

## 5. Complete Source Code (`personal_data_collector.py`)

```python
# ------------------------------------------------------------
# Project: Fundamental Booster - Interactive Personal Data Collector
# ------------------------------------------------------------

# ---------- 1. WELCOME AND INSTRUCTIONS ----------
print("=" * 55)
print("   WELCOME TO THE PERSONAL DATA COLLECTOR")
print("=" * 55)
print("This program asks for your name, age, height and")
print("favourite number, performs some calculations, and shows")
print("the data type and memory address of every variable.")
print("-" * 55)

# ---------- 2. COLLECT INFORMATION ----------
print("\nStep 1: Let's collect your information.\n")

name = input("Enter your name: ")                        # str
age = int(input("Enter your age (whole number): "))      # str -> int
height = float(input("Enter your height in metres (e.g. 1.75): "))  # str -> float
fav_number = int(input("Enter your favourite number: ")) # str -> int

# ---------- 3. DATA PROCESSING ----------
print("\nStep 2: Processing your data...\n")

current_year = 2026
birth_year = current_year - age          # subtraction
age_in_months = age * 12                 # multiplication
height_cm = height * 100                 # multiplication (float)
fav_squared = fav_number ** 2            # power
fav_half = fav_number / 2                # division (float result)

# Type conversions
height_as_int = int(height)              # float -> int (truncates)
height_cm_rounded = round(height_cm)     # float -> int (rounded)
age_as_str = str(age)                    # int -> str
age_as_float = float(age)                # int -> float

# Display each variable with value, type and memory address
variables = {
    "name": name,
    "age": age,
    "height": height,
    "fav_number": fav_number,
    "birth_year": birth_year,
    "age_in_months": age_in_months,
    "height_cm": height_cm,
}

print("Variable details (name | value | type | memory address):")
print("-" * 55)
for var_name, value in variables.items():
    print(f"{var_name:<14} | {str(value):<10} | {str(type(value)):<16} | {id(value)}")

# ---------- 4. DISPLAY RESULTS ----------
print("\nStep 3: Your summary\n")
print("Hello, " + name + "! Nice to meet you.")
print(f"You are {age} years old, so you were born around {birth_year}.")
print(f"That is roughly {age_in_months} months of life!")
print(f"Your height is {height} m, which is {height_cm} cm.")
print(f"Your favourite number {fav_number} squared is {fav_squared}")
print(f"and halved is {fav_half}.")

print("\nType conversions explained:")
print(f"- input() returned text; age was converted str -> int ({age}).")
print(f"- height was converted str -> float ({height}).")
print(f"- float -> int: int({height}) = {height_as_int} (decimal part dropped).")
print(f"- Rounded value: round({height_cm}) = {height_cm_rounded} cm.")
print(f"- int -> str: str({age}) = '{age_as_str}' (type: {type(age_as_str).__name__}).")
print(f"- int -> float: float({age}) = {age_as_float} (type: {type(age_as_float).__name__}).")

# ---------- 5. EXIT MESSAGE ----------
print("\n" + "=" * 55)
print(f"Thank you, {name}, for using the Personal Data Collector!")
print("Keep exploring Python - there is so much more to learn!")
print("=" * 55)
```

---

## 6. Code Walkthrough

1. **Welcome block** - `print()` with `"=" * 55` repeats a character to draw a border.
2. **Input block** - each `input()` returns a string; wrapping it in `int()` or `float()` casts it immediately.
3. **Processing block** - arithmetic operators compute birth year, age in months, height in cm, square and half of the favourite number.
4. **Conversion block** - demonstrates `int()`, `float()`, `str()` and `round()`.
5. **Variable table** - loops over a dictionary and prints name, value, `type()` and `id()` for each variable.
6. **Summary** - uses concatenation (`+`) and f-strings to build friendly messages.
7. **Exit message** - a thank-you and encouragement to keep learning.

---

## 7. How to Run

1. Install Python 3.8 or later: https://www.python.org/downloads/
2. Save the code as `personal_data_collector.py`.
3. Open a terminal in that folder and run:
   ```bash
   python personal_data_collector.py
   ```

---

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
