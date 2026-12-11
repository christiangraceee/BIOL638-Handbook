# Python Basics

Python is a readable programming language commonly used in bioinformatics for data processing, automation, and analysis.

## Variables

Variables store information.

```python
sample_name = "sample_01"
read_count = 1500
quality_score = 97.5
```

## Lists

Lists store multiple values.

```python
samples = ["sample_01", "sample_02", "sample_03"]

print(samples[0])
```

Python uses zero-based indexing, so the first item is at position `0`.

## Loops

A `for` loop repeats an action for each item.

```python
for sample in samples:
    print(sample)
```

## Conditional Statements

Conditional statements allow code to make decisions.

```python
read_count = 1500

if read_count > 1000:
    print("High-read-count sample")
else:
    print("Low-read-count sample")
```

## Functions

Functions organize reusable code.

```python
def calculate_percentage(part, whole):
    return (part / whole) * 100

percentage = calculate_percentage(25, 100)
print(percentage)
```

## Reading a Text File

The `with open()` structure safely opens and closes a file.

```python
with open("samples.txt", "r") as file:
    for line in file:
        print(line.strip())
```

## Useful Tips

- Use meaningful variable names.
- Python requires consistent indentation.
- Python indexing starts at zero.
- Use comments to explain important steps.
- Test code with small input files before using large datasets.
python-modules
## Importing Modules

Modules give Python extra tools and functions. Use `import` at the beginning of a script to access these tools.

```python
import math

number = 25
print(math.sqrt(number))
```

The output is 5.0 because `math.sqrt()` calculates the square root of a number.

The math module is useful for calculations when working with biological data.


## Error Handling

The `try` and `except` statements help prevent a program from crashing when an error happens.

```python
while True:
    try:
        read_count = int(input("Enter read count: "))
        print(read_count)
        break
    except ValueError:
        print("Please enter a number.")
```

The `while` loop allows the user to try again if they enter an invalid value. The `break` statement stops the loop once a valid number is entered.

This is useful when working with data that may contain invalid values.

## User Input

The `input()` function allows users to enter information into a Python program.

```python
sample_name = input("Enter sample name: ")
print("Sample:", sample_name)
```

By default, Python stores user input as text. Use `int()` or `float()` if you need to convert the input into a number.

```python
read_count = int(input("Enter read count: "))
print(read_count)
```

This is useful when working with different samples or numerical data without having to change the original script.
