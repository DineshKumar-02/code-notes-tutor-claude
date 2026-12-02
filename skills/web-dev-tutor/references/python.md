Python is a readable, general-purpose programming language.
It is used for web apps, automation, data, and AI.
Python uses indentation for code blocks.
print("Hello Python")
Variables store values.
Python infers the type automatically.
Variable names should be descriptive.
name = "Dinesh"
age = 21
Common types: int, float, str, bool, list, tuple, set, dict.
type() shows a value type.
Types determine available operations.
Python Study Notes
Python Introduction
Core idea
Example
Python Variables
Core idea
Example
Python Data Types
Core idea
print(type(10))
print(type("hello"))
Integers are whole numbers.
Floats contain decimal points.
Python supports arithmetic operators.
total = 10 + 2.5
print(total)
Casting converts one type to another.
Use int(), float(), str(), and bool().
Invalid conversions raise errors.
age = int("21")
price = float("99.5")
Strings store text.
Use single or double quotes.
Strings are immutable.
Example
Python Numbers
Core idea
Example
Python Casting
Core idea
Example
Python Strings
Core idea
name = "Dinesh"
print(name.upper())
Booleans are True or False.
They control decisions and loops.
Empty values are often falsy.
is_active = True
print(not is_active)
Arithmetic operators calculate values.
Comparison operators compare values.
Logical operators combine conditions.
print(10 % 3)
print(10 > 5 and 5 < 10)
Lists store ordered, changeable values.
Index starts at 0.
Lists allow duplicates.
Example
Python Booleans
Core idea
Example
Python Operators
Core idea
Example
Python Lists
Core idea
marks = [80, 90, 70]
marks.append(95)
Tuples store ordered values.
They cannot be changed after creation.
Useful for fixed records.
point = (10, 20)
Sets store unique values.
They are unordered.
Useful for removing duplicates.
unique = {1, 2, 2, 3}
Dictionaries store key-value pairs.
Keys must be unique.
Access values using keys.
Example
Python Tuples
Core idea
Example
Python Sets
Core idea
Example
Python Dictionaries
Core idea
student = {"name": "Arun", "marks": 90}
print(student["name"])
if runs code when a condition is true.
elif checks another condition.
else runs when none match.
if marks >= 90:
print("Excellent")
elif marks >= 50:
print("Pass")
else:
print("Fail")
match compares a value against patterns.
It is useful for multiple fixed cases.
Use _ as the default case.
match command:
case "start":
print("Starting")
case _:
print("Unknown command")
Example
Python If Else
Core idea
Example
Python Match
Core idea
Example
Python Loops
while repeats while a condition is true.
for iterates through a sequence.
break stops a loop; continue skips an iteration.
for i in range(5):
print(i)
Functions group reusable code.
Parameters accept inputs.
return sends a value back.
def add(a, b):
return a + b
print(add(2, 3))
range() generates number sequences.
It is commonly used with for.
It accepts start, stop, and step values.
for i in range(1, 10, 2):
print(i)
Core idea
Example
Python Functions
Core idea
Example
Python Range
Core idea
Example
Python lists work like arrays.
For numerical arrays, use NumPy.
Lists can store mixed data types.
numbers = [1, 2, 3]
Iterators produce values one at a time.
iter() creates an iterator.
next() gets the next value.
values = iter([1, 2, 3])
print(next(values))
Modules are reusable Python files.
Import them with import.
Use from module import item for specific items.
import math
print(math.sqrt(16))
Python Arrays
Core idea
Example
Python Iterators
Core idea
Example
Python Modules
Core idea
Example
datetime handles dates and times.
Use date, time, and datetime classes.
Format dates with strftime().
from datetime import date
print(date.today())
JSON stores structured data as text.
json.dumps() converts Python to JSON.
json.loads() converts JSON to Python.
import json
data = json.dumps({"name": "Arun"})
Regular expressions match text patterns.
re.search() finds the first match.
Useful for validation and extraction.
import re
print(re.search(r"\d+", "Order 123"))
Python Dates
Core idea
Example
Python JSON
Core idea
Example
Python RegEx
Core idea
Example
PIP installs Python packages.
Use pip install package_name.
Use virtual environments for project isolation.
pip install requests
try contains risky code.
except handles errors.
finally always runs.
try:
number = int("abc")
except ValueError:
print("Invalid number")
f-strings insert variables into text.
They are concise and readable.
Use {} around expressions.
name = "Dinesh"
print(f"Hello, {name}")
Python PIP
Core idea
Example
Python Try Except
Core idea
Example
Python String Formatting
Core idea
Example
None means no value.
It is often a function default result.
Compare using is None.
result = None
if result is None:
print("No result")
input() reads keyboard input.
Input is always a string.
Convert it when numeric values are needed.
age = int(input("Enter age: "))
OOP organizes code using classes and objects.
A class is a blueprint.
An object is an instance of a class.
class Student:
def __init__(self, name):
self.name = name
Python None
Core idea
Example
Python User Input
Core idea
Example
Python OOP
Core idea
Example
Classes define attributes and methods.
Objects hold actual data.
self refers to the current object.
class Student:
def __init__(self, name):
self.name = name
s = Student("Arun")
Inheritance lets a class reuse another class.
The child class gains parent behavior.
Override methods when needed.
class Animal:
def speak(self):
return "Sound"
class Dog(Animal):
def speak(self):
return "Bark"
Files store persistent data.
Use open() with a mode.
Always close files or use with.
Python Classes and Objects
Core idea
Example
Python Inheritance
Core idea
Example
Python File Handling
Core idea
with open("notes.txt", "w") as file:
file.write("Hello")
Exceptions handle runtime problems.
Use specific exception types.
Avoid silently ignoring errors.
try:
value = 10 / 0
except ZeroDivisionError:
print("Cannot divide by zero")
SQLite stores data in a local database file.
Use SQL for creating and querying tables.
Use parameterized queries to prevent SQL injection.
import sqlite3
connection = sqlite3.connect("app.db")
MySQL is a relational database server.
Python connects using a database driver.
Use SQL queries for data operations.
Example
Python Exceptions
Core idea
Example
Python SQLite
Core idea
Example
Python MySQL
Core idea
import mysql.connector
connection = mysql.connector.connect(host="localhost", user="root", password="pass")
MongoDB stores flexible JSON-like documents.
Data is organized into collections.
Queries use dictionaries in Python.
from pymongo import MongoClient
client = MongoClient("mongodb://localhost:27017/")
NumPy handles fast numerical arrays.
It supports vectorized operations.
Useful for data science and ML.
import numpy as np
values = np.array([1, 2, 3])
Pandas works with tabular data.
DataFrame is its main structure.
Useful for cleaning and analyzing data.
Example
Python MongoDB
Core idea
Example
Python NumPy
Core idea
Example
Python Pandas
Core idea
import pandas as pd
data = pd.DataFrame({"name": ["A", "B"]})
Matplotlib creates charts and plots.
pyplot provides a simple interface.
Use it for visual data analysis.
import matplotlib.pyplot as plt
plt.plot([1, 2, 3], [4, 5, 6])
plt.show()
Machine learning learns patterns from data.
Split data into training and testing sets.
Evaluate models with suitable metrics.
from sklearn.model_selection import train_test_split
X_train, X_test, y_train, y_test = train_test_split(X, y)
Data structures organize data efficiently.
Algorithms solve problems step by step.
Choose structures based on access and update needs.
Example
Python Matplotlib
Core idea
Example
Python Machine Learning
Core idea
Example
Python DSA
Core idea
stack = []
stack.append(1)
stack.pop()
Example