# QHO444 | Object-Oriented Programming: From Your First Object to a Universe

**Programming in Practice | BSc Computing Year 1 | Student lab guide**

**Your mission:** build a tiny simulated universe in Python. You will begin with three lines of code and gradually create humans, robots, planets and a universe. By the end, you will plot populations using Matplotlib.

> **How to use this guide:** Type each warm-up in PyCharm and run it. Predict the output before revealing the answer. Do the official activities in order because each activity builds on the previous one. You can go back to any earlier step.

## 0. Getting ready

1. Open your existing GitHub coursework repository in PyCharm.
2. Create a new folder named `week9`. The folder name is an example for this OOP lab. Use your module's specified week folder if different.
3. Create `practice.py` inside it. Use this for the short warm-ups.
4. Later you will create `human.py`, `robot.py`, `planet.py`, `universe.py` and `main.py` inside the same folder.
5. Run `practice.py` after each change. **Run one warm-up at a time** instead of pasting every example together.

```text
repository/
└── week9/
    ├── practice.py        # Your first tiny examples
    ├── human.py           # Activities 1 to 3
    ├── robot.py           # Activities 1 to 3
    ├── planet.py          # Activities 4 and 5
    ├── universe.py        # Activities 6 and 7
    └── main.py            # Your test program
```

You do not need to install anything for Activities 1 to 6. For Activity 7 only, install Matplotlib in the PyCharm terminal using `python -m pip install matplotlib` (or `python3 -m pip install matplotlib` if required).

---

# Part A. Start from zero: What is an object?

## 1. The problem with too many variables

**Scenario: a pet shop.** You have two pets and want to store their names.

```python
pet1_name = "Buddy"
pet2_name = "Rocky"
print(pet1_name)
```

**Output:** `Buddy`

This works. But what happens when we need to store the name, age, energy and actions for 100 pets? We need a way to keep related information and actions together.

**Think:** A **class** is a reusable blueprint. An **object** is one thing created from that blueprint. A car design is a class; your actual car is an object. One blueprint can create many objects.

## 2. Warm-up 1: Your first class, just three lines

In `practice.py`, type:

```python
class Dog:
    pass

buddy = Dog()
print(type(buddy).__name__)
```

**Output:** `Dog`

- `class Dog:` creates the blueprint.
- `pass` means we have not added any instructions yet.
- `buddy = Dog()` creates an **object**, also called an **instance**.
- `Dog` is the class, `buddy` is a variable referring to one object.

**Try:** Add `rocky = Dog()`. You now have two different dog objects from one class.

## 3. Warm-up 2: Give the object information

```python
class Dog:
    pass

buddy = Dog()
buddy.name = "Buddy"
print(buddy.name)
```

**Output:** `Buddy`

`name` is an **attribute**, meaning information stored on an object.

**Scenario:** Think of a student ID card. The student has a name and an ID. Those are attributes. The student might also have an action, such as `display_details()`, which will become a method.

## 4. Warm-up 3: Introducing `__init__` and `self`

Instead of adding a name after creating a dog, ask for the name when the dog is created.

```python
class Dog:
    def __init__(self, name):
        self.name = name

buddy = Dog("Buddy")
rocky = Dog("Rocky")
print(buddy.name)
print(rocky.name)
```

**Output:**

```text
Buddy
Rocky
```

**Read the difficult line from right to left:**

```python
self.name = name
```

- The right-hand `name` is a **parameter**, a temporary value received by `__init__`.
- `self` means **the particular object being initialised or used**.
- `self.name` means **the `name` attribute stored inside that object**.
- `=` puts the received value into the object's attribute.

When `Dog("Buddy")` runs, the parameter `name` receives `"Buddy"`, and this object's `self.name` becomes `"Buddy"`. When `Dog("Rocky")` runs, a different object's `self.name` becomes `"Rocky"`.

**Make it even clearer:** The parameter can have a different name:

```python
class Dog:
    def __init__(self, received_name):
        self.name = received_name
```

`self.name = name` is **not** the same as `name = name`. The latter does not create an object attribute.

## 5. Warm-up 4: Give an object an action

```python
class Dog:
    def __init__(self, name):
        self.name = name

    def bark(self):
        print(f"{self.name} says Woof!")

buddy = Dog("Buddy")
buddy.bark()
```

**Output:** `Buddy says Woof!`

A **method** is a function that belongs to a class. `bark` is a method. `name` is an attribute. Notice that you write `def bark(self)` but call it using `buddy.bark()` without supplying `self`. Python passes the object automatically.

## 6. Warm-up 5: Default values

```python
class Student:
    def __init__(self, name, age=18):
        self.name = name
        self.age = age

ali = Student("Ali")
sarah = Student("Sarah", 21)
print(ali.age)
print(sarah.age)
```

**Output:** `18` followed by `21` on separate lines.

The value `18` is the default used when no age is supplied. Required parameters usually come before optional parameters.

## 7. What is the difference between procedural and object-oriented code?

**Procedural:** A function acts on data supplied to it.

```python
def show_pet(name):
    print(f"This pet is {name}")

show_pet("Buddy")
```

**Object-oriented:** The object holds its own data and provides an action.

```python
class Pet:
    def __init__(self, name):
        self.name = name

    def show(self):
        print(f"This pet is {self.name}")

buddy = Pet("Buddy")
buddy.show()
```

Both approaches are useful. OOP becomes particularly helpful when a program manages many related objects with their own state and behaviour.

### Quick vocabulary

| Word | Simple meaning | Example |
| --- | --- | --- |
| Class | Blueprint | `class Dog:` |
| Object or instance | One thing made using the blueprint | `buddy = Dog("Buddy")` |
| Attribute | Information stored on an object | `buddy.name` |
| Method | Action that belongs to an object | `buddy.bark()` |
| `__init__` | Initialises a new object | `def __init__(self, name):` |
| `self` | Current instance | `self.name` |
| Class attribute | Data on the class, shared unless overridden | `MAX_ENERGY = 100` |
| Instance attribute | Data kept separately for each object | `self.energy = 0` |

---

# Part B. Build the project, one activity at a time

## Activity 1. Basic classes: Human and Robot

**Story:** A game needs humans and robots. Each character has a name, age and energy. A robot begins with 0 energy; a human begins with 100. Both have a maximum energy of 100.

### Step 1. A tiny example of shared and individual information

```python
class Character:
    MAX_ENERGY = 100  # Class attribute

    def __init__(self, name):
        self.name = name  # Instance attribute

one = Character("Alex")
two = Character("Sam")
print(one.MAX_ENERGY)
print(two.name)
```

**Output:** `100` and `Sam`.

The class attribute `MAX_ENERGY` provides the same maximum value for every character. Each object stores its own `name`.

### Step 2. Create `human.py`

```python
class Human:
    MAX_ENERGY = 100

    def __init__(self):
        self.name = "Human"
        self.age = 0
        self.energy = self.MAX_ENERGY

    def display(self):
        print(f"I am {self.name}")


if __name__ == "__main__":
    human = Human()
    human.display()
```

**Output:** `I am Human`

### Step 3. Create `robot.py`

```python
class Robot:
    MAX_ENERGY = 100
    laws = "Protect, Obey and Survive"

    def __init__(self, name="Robot"):
        self.name = name
        self.age = 0
        self.energy = 0

    def display(self):
        print(f"I am {self.name}")

    @staticmethod
    def the_laws():
        print(Robot.laws)

    @classmethod
    def assemble(cls):
        return cls("Assembled Robot")


if __name__ == "__main__":
    robot = Robot()
    robot.display()
    Robot.the_laws()
    assembled = Robot.assemble()
    assembled.display()
```

**Output:**

```text
I am Robot
Protect, Obey and Survive
I am Assembled Robot
```

### Three method types, explained simply

| Type | First parameter | What to remember |
| --- | --- | --- |
| Instance method | `self` | Acts on one object's data, for example `robot.display()` |
| Class method | `cls` | Receives the class; useful for alternative ways to create objects, for example `Robot.assemble()` |
| Static method | Neither `self` nor `cls` | A utility function grouped with a class, for example `Robot.the_laws()` |

**Important distinction:** A class method does **not** need an instance. It receives the class itself as `cls`.

**Checkpoint:** Why does `Human()` start with 100 energy but `Robot()` starts with 0? Look at the assignments in `__init__`.

**Commit:** `git add week9/human.py week9/robot.py` then `git commit -m "Add human and robot classes"` and `git push`.

## Activity 2. Magic methods: Making objects readable

**Story:** You have created a robot but `print(robot)` does not show a useful description. You want a friendly message for users and a detailed description for developers.

### Warm-up first

```python
class Cat:
    def __str__(self):
        return "A friendly cat"

cat = Cat()
print(cat)
```

**Output:** `A friendly cat`

### Add these methods inside `Human` in `human.py`

```python
    def __str__(self):
        return f"Human {self.name} is {self.age} years old."

    def __repr__(self):
        return f"Human(name={self.name!r}, age={self.age}, energy={self.energy})"
```

### Add these methods inside `Robot` in `robot.py`

```python
    def __str__(self):
        return f"Robot {self.name} is {self.age} years old."

    def __repr__(self):
        return f"Robot(name={self.name!r}, age={self.age}, energy={self.energy})"
```

**Test:** In `main.py`, replace its content temporarily with:

```python
from human import Human
from robot import Robot

human = Human()
robot = Robot()

print(human)
print(repr(human))
print(robot)
print(repr(robot))
```

**Expected output:**

```text
Human Human is 0 years old.
Human(name='Human', age=0, energy=100)
Robot Robot is 0 years old.
Robot(name='Robot', age=0, energy=0)
```

**Remember:** `__str__` is the friendly, readable form used by `print(obj)`. `__repr__` is a more detailed, developer-facing representation used by `repr(obj)`. A representation does not have to be executable Python, although that is useful when practical.

**Commit:** `git add week9/` then `git commit -m "Add string representations for humans and robots"` then `git push`.

## Activity 3. Instance methods: Grow, eat and move

**Story:** Your characters should change as the game progresses. Humans and robots can grow older, gain energy and use energy to move.

### Start with one tiny method

```python
class Counter:
    def __init__(self):
        self.number = 0

    def increase(self):
        self.number += 1

counter = Counter()
counter.increase()
print(counter.number)
```

**Output:** `1`. `+= 1` means add one to the current value.

### Add the same three methods to BOTH `Human` and `Robot`

Insert these methods inside each class, at the same indentation level as `display`:

```python
    def grow(self):
        self.age += 1

    def eat(self, amount):
        if amount < 0:
            raise ValueError("Amount cannot be negative")
        self.energy = min(self.MAX_ENERGY, self.energy + amount)

    def move(self, distance):
        if distance < 0:
            raise ValueError("Distance cannot be negative")
        self.energy = max(0, self.energy - distance)
```

`min(100, ...)` prevents energy exceeding 100. `max(0, ...)` prevents energy falling below zero. We reject negative amounts so that eating or moving cannot accidentally reverse their intended effects.

### Test in `main.py`

```python
from human import Human
from robot import Robot

human = Human()
robot = Robot()

human.grow()
human.move(25)
robot.eat(40)
robot.move(15)

print(human.age, human.energy)
print(robot.age, robot.energy)
```

**Output:**

```text
1 75
0 25
```

**Try this:** `robot.eat(500)` should never raise the energy above 100. `human.move(1000)` should not reduce energy below 0.

**Commit:** `git add week9/` then `git commit -m "Add grow eat and move methods"` then `git push`.

## Activity 4. Objects inside objects: Create a Planet

**Story:** A planet contains humans and robots. Rather than storing only names, the planet stores the **actual Human and Robot objects**.

### Small warm-up: A list of objects

```python
from human import Human

people = []
people.append(Human())
people.append(Human())
print(len(people))
```

**Output:** `2`. Each `Human()` creates a separate object.

### Create `planet.py`

```python
from human import Human
from robot import Robot


class Planet:
    def __init__(self, name):
        self.name = name
        self.humans = []
        self.robots = []

    def add_human(self, human):
        self.humans.append(human)

    def remove_human(self, human):
        if human in self.humans:
            self.humans.remove(human)

    def add_robot(self, robot):
        self.robots.append(robot)

    def remove_robot(self, robot):
        if robot in self.robots:
            self.robots.remove(robot)

    def __str__(self):
        return (f"{self.name}: {len(self.humans)} humans, "
                f"{len(self.robots)} robots")

    def __repr__(self):
        return (f"Planet(name={self.name!r}, "
                f"humans={self.humans!r}, robots={self.robots!r})")
```

### Test in `main.py`

```python
from human import Human
from robot import Robot
from planet import Planet

earth = Planet("Earth")
first_human = Human()
first_robot = Robot()
earth.add_human(first_human)
earth.add_robot(first_robot)
print(earth)
print(repr(earth))

earth.remove_human(first_human)
print(earth)
```

**Expected output, first and last lines:**

```text
Earth: 1 humans, 1 robots
Earth: 0 humans, 1 robots
```

The middle line is a detailed `Planet(...)` representation including a list of humans and a list of robots. Try `print(repr(earth))` to see it.

**Why use `if human in self.humans`?** It avoids an error if you try to remove an object that is not on the planet.

**Commit:** `git add week9/` then `git commit -m "Create planet with lists of inhabitants"` then `git push`.

## Activity 5. Use a dictionary instead of two lists

**Story:** A dictionary provides a single location for different categories of inhabitants. You learned dictionaries in Week 7.

### Warm-up: A dictionary with lists

```python
inhabitants = {"humans": [], "robots": []}
inhabitants["humans"].append("Ali")
print(inhabitants["humans"])
```

**Output:** `['Ali']`.

### Replace the contents of `planet.py` with this updated version

```python
from human import Human
from robot import Robot


class Planet:
    def __init__(self, name):
        self.name = name
        self.inhabitants = {"humans": [], "robots": []}

    def add_human(self, human):
        self.inhabitants["humans"].append(human)

    def remove_human(self, human):
        if human in self.inhabitants["humans"]:
            self.inhabitants["humans"].remove(human)

    def add_robot(self, robot):
        self.inhabitants["robots"].append(robot)

    def remove_robot(self, robot):
        if robot in self.inhabitants["robots"]:
            self.inhabitants["robots"].remove(robot)

    def __str__(self):
        human_count = len(self.inhabitants["humans"])
        robot_count = len(self.inhabitants["robots"])
        return f"{self.name}: {human_count} humans, {robot_count} robots"

    def __repr__(self):
        return (f"Planet(name={self.name!r}, "
                f"inhabitants={self.inhabitants!r})")
```

**Test in `main.py`:**

```python
from human import Human
from robot import Robot
from planet import Planet

mars = Planet("Mars")
mars.add_human(Human())
mars.add_robot(Robot())
mars.add_robot(Robot())
print(mars)
print(mars.inhabitants.keys())
```

**Output:**

```text
Mars: 1 humans, 2 robots
dict_keys(['humans', 'robots'])
```

**Notice:** The `Planet` method names do not change. Only the way inhabitants are stored inside the object changes.

**Commit:** `git add week9/` then `git commit -m "Store planet inhabitants in a dictionary"` then `git push`.

## Activity 6. Multiple classes: Create a Universe

**Story:** Your universe contains several planets. Each planet contains a randomly generated number of Human and Robot objects.

### Very small warm-up: Random numbers

```python
import random

number = random.randint(1, 3)
print(number)
```

**Output:** `1`, `2` or `3` (the result varies). Now replace a number with a loop that creates objects.

### Create `universe.py`

```python
import random
from human import Human
from robot import Robot
from planet import Planet


class Universe:
    def __init__(self):
        self.planets = []

    def generate(self):
        planet = Planet(f"Planet {len(self.planets) + 1}")

        for _ in range(random.randint(1, 5)):
            planet.add_human(Human())

        for _ in range(random.randint(1, 5)):
            planet.add_robot(Robot())

        self.planets.append(planet)
        return planet
```

**Explain slowly:** `generate()` creates one `Planet`, adds a random number of humans and robots, adds the planet to `self.planets`, then returns the planet. The underscore `_` is a conventional loop variable when we do not need its value.

### Test in `main.py`

```python
from universe import Universe

universe = Universe()

for _ in range(3):
    universe.generate()

for planet in universe.planets:
    print(planet)
```

**Example output:**

```text
Planet 1: 2 humans, 4 robots
Planet 2: 5 humans, 1 robots
Planet 3: 1 humans, 3 robots
```

Numbers vary every time. **Challenge:** What happens if you change `range(3)` to `range(5)`?

**Commit:** `git add week9/` then `git commit -m "Add universe that generates planets"` then `git push`.

## Activity 7. Visualise planet populations with Matplotlib

**Story:** A universe with many planets is hard to compare using printed text. A chart makes the differences easier to see.

### Start with the simplest graph

Install Matplotlib if needed:

```bash
python -m pip install matplotlib
```

Test this independently in `practice.py`:

```python
import matplotlib.pyplot as plt

plt.bar(["Earth", "Mars"], [5, 3])
plt.ylabel("Population")
plt.show()
```

A bar chart appears showing 5 for Earth and 3 for Mars.

### Add this method INSIDE `Universe` in `universe.py`

First add this import at the top of `universe.py`:

```python
import matplotlib.pyplot as plt
```

Then add the method to `class Universe`:

```python
    def show_populations(self, selection):
        if not self.planets:
            print("Generate at least one planet first.")
            return

        names = []
        counts = []

        for planet in self.planets:
            humans = len(planet.inhabitants["humans"])
            robots = len(planet.inhabitants["robots"])
            names.append(planet.name)

            if selection == "human":
                counts.append(humans)
            elif selection == "robot":
                counts.append(robots)
            else:
                counts.append(humans + robots)

        plt.figure(figsize=(8, 4))
        plt.bar(names, counts)
        plt.title(f"Planet populations: {selection}")
        plt.xlabel("Planet")
        plt.ylabel("Number of inhabitants")
        plt.tight_layout()
        plt.show()
```

### Final `main.py`

```python
from universe import Universe

universe = Universe()

for _ in range(4):
    universe.generate()

for planet in universe.planets:
    print(planet)

universe.show_populations("human")   # Human population
universe.show_populations("robot")   # Robot population
universe.show_populations("all")     # Combined population
```

Three bar charts appear, one at a time. Close each Matplotlib window to display the next. The numbers vary because the inhabitants were randomly generated.

**Commit:** `git add week9/` then `git commit -m "Visualise universe populations with matplotlib"` then `git push`.

---

# Part C. Your own experiments

Complete these after the main activities. These are short, optional challenges.

1. **Pet shelter:** Create a `Pet` class with `name` and `age`, then a `describe()` method.
2. **Gaming:** Create a `Player` class with `name` and `health=100`. Add a `take_damage(amount)` method that never lets health drop below 0.
3. **University:** Create a `Course` object containing a list of `Student` objects. Add a method for enrolling a student.
4. **Space exploration:** Allow `Universe.generate()` to accept a custom planet name.

<details><summary>Hints for the optional challenges</summary>

- Pet: follow the `Dog` example, replacing `bark()` with `describe()`.
- Player: use `self.health = max(0, self.health - amount)` after checking the amount.
- Course: create `self.students = []` in `__init__`; use `.append(student)`.
- Universe: accept a `name` parameter and pass it to `Planet(name)`.

</details>

# Part D. Common mistakes and fixes

| Problem | What to check |
| --- | --- |
| `NameError: name 'Robot' is not defined` | Did you use `from robot import Robot`? |
| `TypeError` about missing `self` | Did you call the method on an object, such as `robot.display()`? |
| `AttributeError` for `.name` | Did your `__init__` use `self.name = name`? |
| Import problems | Are `human.py`, `robot.py`, `planet.py`, `universe.py` and `main.py` in the same folder? |
| Indentation errors | Are methods indented inside the class, and method bodies inside their definitions? |
| `ModuleNotFoundError: matplotlib` | Install Matplotlib into the Python interpreter configured in PyCharm. |
| Planet counts are different | Random populations change between runs. This is expected. |
| `__repr__` or `__str__` prints `None` | These methods must **return** a string, not just call `print()`. |

# Part E. Five-minute knowledge check

1. Is `Robot` a class or an object? **Class**.
2. What does `robot = Robot()` do? **Creates an object from the class**.
3. What is `self.energy`? **An attribute on the current object**.
4. Why is `MAX_ENERGY` written outside `__init__`? **It is a class attribute**.
5. What happens when `print(robot)` runs and `__str__` exists? **Python uses its returned string**.
6. What does `@classmethod` receive first? **The class, conventionally named `cls`**.
7. Why does a Planet contain objects rather than only strings? **Each inhabitant can store attributes and perform methods**.
8. What changes in Activity 5? **The planet uses a dictionary with `humans` and `robots` lists instead of two separate list attributes**.
9. What does `Universe.generate()` create? **One planet with randomly generated humans and robots**.
10. What does `show_populations("robot")` show? **Robot counts for each planet**.

# Finish: Submit your GitHub progress

From the repository root:

```bash
git status
git add week9/
git commit -m "Complete OOP universe lab"
git push
```

Make a commit after each activity where possible. If you already committed everything, you do not need an extra identical commit. Check your repository online to confirm that the files have been pushed.

## What you should understand before leaving

- A **class** is a blueprint; an **object** is a particular instance.
- **`self`** refers to the current object, while `name` is often only a parameter. `self.name = name` stores the received value on that object.
- **Attributes** hold data; **methods** perform actions.
- **Instance methods** use `self`, **class methods** use `cls`, and **static methods** do not receive either automatically.
- **`__str__`** and **`__repr__`** control how objects are represented as strings.
- Objects can **contain other objects**. A Universe contains Planets; a Planet contains Humans and Robots.
- A **dictionary** can group related lists, and a **bar chart** can compare the populations.

**Further reading:** [Python classes tutorial](https://docs.python.org/3/tutorial/classes.html) | [Python data model](https://docs.python.org/3/reference/datamodel.html) | [Matplotlib tutorials](https://matplotlib.org/stable/tutorials/index.html)
