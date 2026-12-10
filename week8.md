# QHO444 – Week 8: Data Visualisation and Introduction to OOP

**Programming in Practice (Python) | BSc Computing Year 1 | Student seminar/lab**

**Today's mission:** Create a few charts, then build your first Python objects. **We will move from very easy to medium difficulty.** You do not need previous experience with Matplotlib, Pandas or classes.

## Learning goals

By the end, you should be able to:

1. Explain why graphs help people understand data.
2. Draw and label a line graph using Matplotlib.
3. Change line colours, markers and line styles.
4. Use simple functions and lists to create a path plot.
5. Describe the difference between a **class** and an **object**.
6. Create objects, attributes, methods and default parameters in Python.
7. Save your files and push the completed lab to GitHub.

## 0. Set up your project (5 minutes)

Open PyCharm and create a `week8` folder in your existing QHO444 project. Your structure should be:

```text
QHO444/
└── week8/
    ├── plots.py
    ├── person.py
    └── optional_pandas.py  (only if you try the bonus)
```

Select the Python interpreter for your project. Open the **PyCharm Terminal** and try:

```bash
python -m pip install matplotlib pandas
```

On some systems, use `python3 -m pip install matplotlib pandas`. If these packages are already installed, pip will tell you. **Only Matplotlib is required for the core chart exercises; Pandas is an optional introduction.**

**Quick check:** In `plots.py`, type:

```python
import matplotlib.pyplot as plt
print("Matplotlib is ready")
```

Run it. If you see the message without an import error, continue. If the module cannot be found, check whether PyCharm is using the interpreter where you installed it. If the chart window doesn't appear later, use `plt.savefig("my_chart.png")` before `plt.show()` and open the image file.

---

# Part A. Understanding data visualisation (10 minutes)

## 1. Why draw a chart?

Imagine a university cafe records how many coffees it sells each day:

```text
Monday 10 | Tuesday 15 | Wednesday 12 | Thursday 22 | Friday 30
```

Numbers are useful, but a chart makes the trend easier to see. A **line chart** is useful for change over time, a **bar chart** for comparing categories, and a **pie chart** for showing parts of a whole (when appropriate).

**Predict:** Which day sold the most coffees? Which two days show the largest increase? Answers: Friday; Thursday to Friday (8 coffees).

### Historical stories: charts that changed decisions

- **Charles Minard (1869)** used the width of bands in his diagram of Napoleon's 1812 Russian campaign to show the dramatic reduction in troop numbers and added temperature information. The original graphic is much richer than a simple line chart. [View the historical graphic](https://en.wikipedia.org/wiki/Charles_Joseph_Minard#The_map_of_Napoleon's_Russian_campaign).
- **John Snow (1854)** mapped cholera deaths around London's Broad Street pump. The pattern helped support an argument about contaminated water. [Learn about Snow's map](https://en.wikipedia.org/wiki/1854_Broad_Street_cholera_outbreak).
- **Florence Nightingale (1850s)** used polar-area diagrams to communicate that disease accounted for much mortality during the Crimean War. [See her diagrams](https://en.wikipedia.org/wiki/Florence_Nightingale#Statistics_and_sanitary_reform).

**Class discussion:** What is easier to understand in each visual than in a long list of numbers?

## 2. Your first graph: just five lines

Replace the practice code in `plots.py` with:

```python
import matplotlib.pyplot as plt

x = [1, 2, 3]
y = [2, 4, 6]
plt.plot(x, y)
plt.show()
```

**Try it:** Run the program. Matplotlib draws points `(1,2)`, `(2,4)` and `(3,6)` and connects them. `x` describes horizontal positions; `y` describes vertical positions. There must be the same number of x and y values.

**Tiny challenge:** Change `y` to `[5, 3, 7]`. What changes? Only the graph's shape.

### Other chart types (watch, don't memorise)

```python
# For comparison across categories:
plt.bar(["Mon", "Tue", "Wed"], [10, 15, 12])
plt.show()
```

```python
# For parts of a whole:
plt.pie([50, 30, 20], labels=["Python", "Java", "Other"])
plt.show()
```

Matplotlib also supports `plt.step()` for a stepped line. **Note:** `plt.bar()` creates a bar chart, not a histogram; `plt.hist()` is for distributions of numerical values.

---

# Part B. Four short Matplotlib activities (30–40 minutes)

## Activity 1 — Plot the first five square numbers (easy)

**Scenario:** You want a graph of the square numbers 1, 4, 9, 16, 25.

**Steps**

1. In `week8/plots.py`, define a function `display_line(x_values, y_values)`.
2. Inside it, draw the x and y values with `plt.plot()` and display the graph.
3. Define `run_task1()` with `x_values = [1, 2, 3, 4, 5]` and `y_values = [1, 4, 9, 16, 25]`.
4. Call `display_line()` with both lists.
5. Run `run_task1()` from the main block and confirm the upward-curving line.

<details><summary>Show one complete solution and explanation</summary>

```python
import matplotlib.pyplot as plt

def display_line(x_values, y_values):
    plt.plot(x_values, y_values, marker="o")
    plt.title("Square numbers")
    plt.xlabel("Number")
    plt.ylabel("Square")
    plt.show()

def run_task1():
    x_values = [1, 2, 3, 4, 5]
    y_values = [1, 4, 9, 16, 25]
    display_line(x_values, y_values)

if __name__ == "__main__":
    run_task1()
```

`display_line` receives two lists; `run_task1` prepares those lists. `marker="o"` draws circles at data points. The graph shows y = x squared for x = 1 through 5.
</details>

**Quick change:** Add `plt.grid(True)` before `plt.show()`.

## Activity 2 — Draw three nested squares (easy → medium)

**Scenario:** Draw small, medium and large squares like a map of three zones. Each square is a **closed path**: repeat the first coordinate at the end.

1. Add `small()`, `medium()` and `large()` functions to `plots.py`.
2. In each function, draw a square using x and y lists with **five** points.
3. Use **red dotted circles** (`'ro:'`), **green dashed squares** (`'gs--'`) and **blue solid pentagons** (`'bp-'`).
4. Call all three functions before a single `plt.show()`. Use equal axis scaling so squares don't look stretched.

<details><summary>Show solution</summary>

```python
import matplotlib.pyplot as plt

def small():
    plt.plot([-1, 1, 1, -1, -1], [-1, -1, 1, 1, -1], "ro:", label="Small")

def medium():
    plt.plot([-2, 2, 2, -2, -2], [-2, -2, 2, 2, -2], "gs--", label="Medium")

def large():
    plt.plot([-3, 3, 3, -3, -3], [-3, -3, 3, 3, -3], "bp-", label="Large")

def run_task2():
    small()
    medium()
    large()
    plt.axis("equal")
    plt.title("Three nested squares")
    plt.legend()
    plt.grid(True)
    plt.show()

if __name__ == "__main__":
    run_task2()
```

**Why five values?** Four corners plus the first corner repeated to close the shape. A format such as `"ro:"` combines red (`r`), circle (`o`), dotted (`:`).
</details>

## Activity 3 — Build a path from four coordinates (medium)

**Scenario:** A robot follows four points entered by the user. We will reuse tuples and lists from previous weeks.

1. Write `coordinate()` to ask for x and y, convert each to a number, and return `(x, y)`.
2. Write `path()` to call `coordinate()` four times, building separate x and y lists.
3. Write `run_task3()` to plot the path with a **red dashed line and circular markers** and label the axes.
4. Test with `(1,5), (1,10), (5,5), (5,10)`. The chart joins points in **input order**.

<details><summary>Show solution</summary>

```python
import matplotlib.pyplot as plt

def coordinate():
    x = float(input("Enter x: "))
    y = float(input("Enter y: "))
    return (x, y)

def path():
    print("Retrieving path...")
    x_values = []
    y_values = []
    for _ in range(4):
        data = coordinate()
        x_values.append(data[0])
        y_values.append(data[1])
    return [x_values, y_values]

def run_task3():
    values = path()
    plt.plot(values[0], values[1], "ro--")
    plt.xlabel("X position")
    plt.ylabel("Y position")
    plt.title("Robot path")
    plt.grid(True)
    plt.show()

if __name__ == "__main__":
    run_task3()
```

`coordinate()` returns a tuple; `path()` returns a list containing two lists. `values[0]` is the complete list of x coordinates.
</details>

## Activity 4 — Let users customise their chart (medium, optional if short on time)

**Scenario:** A student chooses line style, colour and marker. A dictionary stores these settings.

1. Write `data()` to ask for line style (`:`, `--`, `-`), colour (`r`, `g`, `b`) and marker (`o`, `s`, `^`). Return a dictionary.
2. Write `generate()` to ask how many lines to draw and repeat the choice process.
3. Use `random.sample(range(1, 21), 5)` to produce five example y values; use x values `[1,2,3,4,5]`.
4. Write `run()` to print `Running...`, call `generate()` and print `Done!`.

<details><summary>Show solution</summary>

```python
import random
import matplotlib.pyplot as plt

def data():
    line = input("Line style (:, --, -): ")
    colour = input("Colour (r, g, b): ")
    marker = input("Marker (o, s, ^): ")
    if line not in (":", "--", "-"):
        line = "-"
    if colour not in ("r", "g", "b"):
        colour = "b"
    if marker not in ("o", "s", "^"):
        marker = "o"
    return {"line": line, "colour": colour, "marker": marker}

def generate():
    count = int(input("How many lines would you like to display? "))
    for n in range(count):
        settings = data()
        x = [1, 2, 3, 4, 5]
        y = random.sample(range(1, 21), 5)
        plt.plot(x, y, linestyle=settings["line"],
                 color=settings["colour"], marker=settings["marker"],
                 label=f"Line {n + 1}")
    plt.title("Custom lines")
    plt.xlabel("X")
    plt.ylabel("Y")
    plt.legend()
    plt.show()

def run():
    print("Running...")
    generate()
    print("Done!")

if __name__ == "__main__":
    run()
```

Input checks default unsupported choices to sensible values. `random.sample` gives example data, so the graph changes between runs.
</details>

**Important:** Only call **one** task at the bottom of `plots.py` at a time, for example `run_task2()` or `run_task3()`. Leave earlier functions in place; change only the final call.

### 5-minute Pandas introduction (optional bonus, not required)

Pandas helps you work with **tables** of data, called DataFrames. Matplotlib makes the chart. This is a tiny example with **no downloaded datasets**:

```python
import pandas as pd
import matplotlib.pyplot as plt

sales = pd.DataFrame({
    "Day": ["Mon", "Tue", "Wed"],
    "Coffees": [10, 15, 12]
})

print(sales)
sales.plot(x="Day", y="Coffees", kind="bar", legend=False)
plt.ylabel("Coffees sold")
plt.show()
```

**Remember:** Pandas = organise/analyse the table. Matplotlib = draw the graph. This bonus can go in `optional_pandas.py`.

---

# Part C. Object-Oriented Programming: start very small (45–55 minutes)

## 3. Why do we need objects?

Imagine a game with two players. So far you might have used separate variables:

```python
name1 = "Ali"
score1 = 10
name2 = "Maya"
score2 = 20
```

This works for two players, but gets messy when there are 100. **Object-oriented programming (OOP)** groups **data** and **behaviour** together into objects.

**Analogy:** A **class** is the blueprint for a house; an **object** is one house built from that blueprint. You can create many houses from one blueprint.

- **Class:** a definition or blueprint.
- **Object:** an instance created from a class.
- **Attribute:** data belonging to an object, such as name or age.
- **Method:** a function defined on a class, such as `display()`.
- **`self`:** the current object passed to an instance method.
- **`__init__`:** the initialiser that sets up a newly created object's state.

## OOP Warm-up 1 — Your very first class (very easy)

Create `week8/person.py`:

```python
class Dog:
    pass

my_dog = Dog()
print(type(my_dog))
```

`class Dog:` declares a new type. `pass` says “no instructions yet.” `my_dog = Dog()` creates an object. Don't worry about the printed type's full name.

## OOP Warm-up 2 — Give the object data (easy)

```python
class Dog:
    pass

my_dog = Dog()
my_dog.name = "Buddy"
print(my_dog.name)
```

**Expected:** `Buddy`. The object now has a `name` attribute. We will soon learn a better way to give every Dog a name automatically.

## OOP Warm-up 3 — Introduce __init__ (easy)

```python
class Dog:
    def __init__(self, name):
        self.name = name

buddy = Dog("Buddy")
rocky = Dog("Rocky")
print(buddy.name)
print(rocky.name)
```

**Expected:** `Buddy` and `Rocky` on separate lines. `name` is the value supplied when creating the dog; `self.name` saves it on that specific object. **Two objects, one class.**

## OOP Warm-up 4 — Add a method (easy)

```python
class Dog:
    def __init__(self, name):
        self.name = name

    def bark(self):
        print(f"{self.name} says Woof!")

buddy = Dog("Buddy")
buddy.bark()
```

**Expected:** `Buddy says Woof!`. `bark` is a **method**, because it belongs to the class. When calling `buddy.bark()`, you do **not** type `self`; Python supplies the object automatically.

## OOP Warm-up 5 — Optional/default values (easy → medium)

```python
class Dog:
    def __init__(self, name, age=0):
        self.name = name
        self.age = age

buddy = Dog("Buddy")
rocky = Dog("Rocky", 3)
print(buddy.age)  # 0
print(rocky.age)  # 3
```

`age=0` is a **default parameter**. If the age is not supplied, 0 is used.

---

# Part D. Official OOP topic — Person class (20–25 minutes)

## Main OOP mission: Build a Person class

**Scenario:** A university application stores people with a name, age and weight. A method can display each person's details.

**Steps**

1. Keep using `week8/person.py` (replace the warm-up code when ready).
2. Write `class Person:`.
3. Add `__init__(self, name, age=0, weight=0)`.
4. Inside `__init__`, assign `self.name`, `self.age` and `self.weight`.
5. Add `display(self)` to print an informative sentence.
6. Create `jane = Person("Jane Smith")` and call `jane.display()`.
7. Create a second person with supplied age and weight.

<details><summary>Show complete official Person example</summary>

```python
class Person:
    def __init__(self, name, age=0, weight=0):
        self.name = name
        self.age = age
        self.weight = weight

    def display(self):
        print(f"{self.name} is {self.age} years old and weighs {self.weight}kg")

jane = Person("Jane Smith")
jane.display()

alex = Person("Alex", 26, 65)
alex.display()
```

**Expected:**

```text
Jane Smith is 0 years old and weighs 0kg
Alex is 26 years old and weighs 65kg
```

The first object uses the default age and weight. The second overrides both values.
</details>

### What happens when we call a method?

1. `jane = Person("Jane Smith")` creates a new object.
2. Python runs `__init__` for that object.
3. `self.name` is set to `"Jane Smith"`; age and weight use defaults.
4. `jane.display()` reads attributes from **jane**, not from every Person.

### Independent OOP challenge (medium)

Create `student.py` containing a `Student` class with `name` and `mark` attributes and a `show_result()` method. If the mark is at least 40, print `Pass`; otherwise print `Fail`. Make two students and test both outcomes.

<details><summary>Show independent challenge solution</summary>

```python
class Student:
    def __init__(self, name, mark):
        self.name = name
        self.mark = mark

    def show_result(self):
        if self.mark >= 40:
            print(f"{self.name}: Pass")
        else:
            print(f"{self.name}: Fail")

ali = Student("Ali", 65)
sam = Student("Sam", 32)
ali.show_result()
sam.show_result()
```

This combines attributes, methods and an `if` statement from previous weeks.
</details>

---

# Part E. Test your understanding (5 minutes)

Try to answer these **before** checking:

1. What does `plt.plot(x, y)` do? **Draws a graph of y values against x values.**
2. Why do we repeat a square's first point at the end? **To close the shape.**
3. When do we use a bar chart? **To compare categories.**
4. What is a class? **A blueprint for creating objects.**
5. What is an object? **An instance of a class.**
6. What does `self.name = name` mean? **Save the supplied name on the current object.**
7. Why do we use `__init__`? **To initialise the object's attributes.**
8. What does `age=0` mean? **Use 0 if no age is supplied.**
9. Do we write `person.display(self)` when calling a method? **No; use `person.display()`.**

## Common problems

| Problem | What to check |
|---|---|
| `ModuleNotFoundError: matplotlib` | Install into PyCharm's selected Python interpreter. |
| `ValueError: x and y must have same first dimension` | Your x and y lists have different lengths. |
| Graph window doesn't appear | Try `plt.savefig("chart.png")` before `plt.show()`; inspect the file. |
| Plot looks like a rectangle, not a square | Use `plt.axis("equal")`. |
| `TypeError` when creating `Person` | Check required `__init__` arguments and default values. |
| `AttributeError` for `.name` or `.display()` | Check spelling and indentation inside the class. |
| `NameError: self is not defined` | `self` belongs inside instance-method definitions, not in calls such as `jane.display()`. |

## Save to GitHub

From your project/repository root:

```bash
git status
git add week8/
git commit -m "Completed Week 8 plotting and OOP exercises"
git push
```

If you have not yet completed the optional activities, commit the work you have finished. Don't include virtual-environment folders or unnecessary generated files in Git.

## Official documentation and visual references

- [Matplotlib quick start](https://matplotlib.org/stable/users/explain/quick_start.html)
- [Matplotlib `plot()` reference](https://matplotlib.org/stable/api/_as_gen/matplotlib.pyplot.plot.html)
- [Pandas: getting started](https://pandas.pydata.org/docs/getting_started/)
- [Python tutorial: classes](https://docs.python.org/3/tutorial/classes.html)

**End-of-seminar target:** I can create one useful chart, explain the difference between a class and an object, and write a simple class with attributes and a method.
