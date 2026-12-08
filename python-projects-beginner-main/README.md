# Python Projects Series

A curated series of beginner-friendly Python projects to practice coding, improve problem-solving skills, and learn real-world applications of Python.

---

## Project 1: Calculator (CLI) 🔢💻

**Problem Statement:**
Build a simple command-line calculator that performs basic arithmetic: addition, subtraction, multiplication, and division.

**What You'll Learn:**
- Taking user input  
- Writing functions  
- Using if/else statements  
- Handling edge cases (like division by zero)

**Python Code:**
```python
def add(x, y):
    return x + y

def subtract(x, y):
    return x - y

def multiply(x, y):
    return x * y

def divide(x, y):
    if y == 0:
        return "Error: Division by zero"
    return x / y

print("=== Simple Calculator ===")
print("Choose operation:")
print("1. Add (+)")
print("2. Subtract (-)")
print("3. Multiply (*)")
print("4. Divide (/)")

op = input("Enter your choice (+, -, *, /): ")
a = float(input("Enter first number: "))
b = float(input("Enter second number: "))

if op == '+':
    result = add(a, b)
elif op == '-':
    result = subtract(a, b)
elif op == '*':
    result = multiply(a, b)
elif op == '/':
    result = divide(a, b)
else:
    result = "Invalid operator"

print("Result:", result)
```

**Sample Input:**
```
Enter your choice (+, -, *, /): +
Enter first number: 10  
Enter second number: 5
```

**Output:**
```
Result: 15.0
```

---

## Project 2: To-Do List (CLI) 📝

**Problem Statement:**
Create a command-line To-Do List app that lets users add, view, and delete tasks during a session.

**What You'll Learn:**
- List operations in Python  
- Using loops and conditionals  
- Handling user input  
- Basic CLI app logic

**Python Code:**
```python
todo_list = []

def show_tasks():
    if not todo_list:
        print("No tasks yet.")
    else:
        for i, task in enumerate(todo_list, 1):
            print(f"{i}. {task}")

def add_task(task):
    todo_list.append(task)
    print("Task added.")

def delete_task(index):
    if 0 < index <= len(todo_list):
        removed = todo_list.pop(index - 1)
        print(f"Deleted: {removed}")
    else:
        print("Invalid task number.")

while True:
    print("\n=== To-Do List ===")
    print("1. View Tasks")
    print("2. Add Task")
    print("3. Delete Task")
    print("4. Exit")

    choice = input("Choose an option (1-4): ")

    if choice == '1':
        show_tasks()
    elif choice == '2':
        task = input("Enter task: ")
        add_task(task)
    elif choice == '3':
        show_tasks()
        try:
            idx = int(input("Enter task number to delete: "))
            delete_task(idx)
        except ValueError:
            print("Please enter a valid number.")
    elif choice == '4':
        print("Goodbye!")
        break
    else:
        print("Invalid option.")
```

**Sample Interaction:**
```
Choose an option (1-4): 2  
Enter task: Learn Python  
Task added.

Choose an option (1-4): 1  
1. Learn Python
```

**Output:**
```
Tasks listed and managed via CLI
```

---

## Project 3: Number Guessing Game 🎯

**Problem Statement:**
Build a CLI game where the user has to guess a randomly generated number within a limited number of attempts.

**What You'll Learn:**
- Using `random` module  
- Conditional logic  
- Loops & user input  
- Feedback system in games

**Python Code:**
```python
import random

number = random.randint(1, 100)
attempts = 0
max_attempts = 7

print("🎲 Guess the Number (1 to 100)")

while attempts < max_attempts:
    try:
        guess = int(input(f"Attempt {attempts+1}: Enter your guess: "))
        attempts += 1

        if guess == number:
            print("🎉 Correct! You guessed it.")
            break
        elif guess < number:
            print("📉 Too low!")
        else:
            print("📈 Too high!")

    except ValueError:
        print("❌ Please enter a valid number.")

if attempts == max_attempts and guess != number:
    print(f"😢 Out of attempts! The number was {number}.")
```

---

## Project 4: Unit Converter 🌍

**Problem Statement:**
Create a CLI app that converts units (like km to miles, Celsius to Fahrenheit) based on user input.

**Python Code:**
```python
def km_to_miles(km):
    return km * 0.621371

def miles_to_km(miles):
    return miles / 0.621371

def c_to_f(celsius):
    return (celsius * 9/5) + 32

def f_to_c(fahrenheit):
    return (fahrenheit - 32) * 5/9

print("🌍 Unit Converter")
print("1. Kilometers to Miles")
print("2. Miles to Kilometers")
print("3. Celsius to Fahrenheit")
print("4. Fahrenheit to Celsius")

choice = input("Choose conversion (1-4): ")

try:
    if choice == '1':
        km = float(input("Enter kilometers: "))
        print(f"{km} km = {km_to_miles(km):.2f} miles")
    elif choice == '2':
        miles = float(input("Enter miles: "))
        print(f"{miles} miles = {miles_to_km(miles):.2f} km")
    elif choice == '3':
        c = float(input("Enter Celsius: "))
        print(f"{c}°C = {c_to_f(c):.2f}°F")
    elif choice == '4':
        f = float(input("Enter Fahrenheit: "))
        print(f"{f}°F = {f_to_c(f):.2f}°C")
    else:
        print("❌ Invalid choice.")
except ValueError:
    print("❌ Please enter a valid number.")
```

---

## Project 5: Digital Clock 🕒

**Problem Statement:**
Build a simple digital clock using Python that updates in real time.

**Python Code:**
```python
from tkinter import Label, Tk  
import time  

app = Tk()  
app.title("🕒 Digital Clock")  
app.geometry("300x100")  
app.resizable(False, False)  
app.configure(bg="black")  

clock_label = Label(app, bg="black", fg="cyan", font=("Helvetica", 40), relief='flat')  
clock_label.place(x=20, y=20)

def update_time():
    current_time = time.strftime("%H:%M:%S")
    clock_label.config(text=current_time)
    clock_label.after(1000, update_time)

update_time()  
app.mainloop()