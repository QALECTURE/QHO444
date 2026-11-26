# QHO444 – Programming in Practice (Python)
## Week 6 Seminar Lab: Your First Files → TXT → CSV

**Level:** BSc Computing Year 1 · **Approach:** Start tiny, run every example, then build the official activities.  
**Tools:** PyCharm and Python 3 · **No external Python packages required.**

> **Today's goal:** By the end, you should be able to create a file, save some text, read it back, read several lines, and work with a simple CSV file. Don't copy everything at once. **Type, run, check, then move on.**

## 1. Our plan

| Stage | What you will actually do | Difficulty |
|---|---|---|
| Warm-up A | Create `demo.txt` and write `Hello` | Very easy |
| Warm-up B | Read `demo.txt` and add another line | Very easy |
| Warm-up C | Read a few characters and loop through lines | Easy |
| TXT Activity 1 | Find the current folder | Easy |
| TXT Activity 2 | Read a library file in three ways | Building up |
| TXT Activity 3 | Search the library line by line | Building up |
| TXT Activity 4 | Separate book and section names into a new file | Challenge |
| CSV Activities 1–3 | Read, extract, and append clothing records | Challenge |

**Work at your own pace.** After each step, compare your output with the example. Your lecturer will demonstrate the first steps.

---

# Part A – Five-minute introduction

## 2. What is a file? A relatable example

Think of your phone's Notes app. You type a shopping list, save it, close the app, and open it later. The words are still there because they were **saved**.

Python variables alone do not automatically save their values for the next run. A **file** lets your program store data on disk.

- `demo.txt` – plain text (like a basic note)
- `clothing.csv` – a table stored as text (like a simple spreadsheet)
- `songs.json` – structured text often used between apps
- `.jpg` / `.png` – image formats (not plain text)

**Think:** Python program → writes data → file → Python program reads it later.

## 3. Set up your lab folder (do this first)

In your existing PyCharm repository/project:

1. Right-click your project → **New → Directory** → name it `week6`.
2. Right-click `week6` → **New → Python File** → name it `demo.py`.
3. The final folder structure will look like this (we will create the other files later):

```text
your-github-project/
└── week6/
    ├── demo.py
    ├── demo.txt              ← created by your Python code
    ├── txt_file_tasks.py     ← later
    ├── library.txt           ← later
    ├── books.txt             ← later
    ├── section-books.txt     ← created by your Python code
    ├── csv_tasks.py          ← later
    ├── clothing.csv          ← later
    └── exported_items.csv    ← later
```

**Important: where does Python create/find a file?** Relative paths such as `"demo.txt"` are resolved from the **current working directory**, which PyCharm may set to the project root. For all examples below, set your **Run → Edit Configurations → Working directory** to your `week6` folder. Alternatively, open the PyCharm terminal, change into `week6`, and run your scripts there:

```bash
cd week6
python demo.py
```

On some macOS/Linux setups use `python3 demo.py`; on Windows, `py demo.py` may also work. If you are already in the `week6` folder, **do not** run `cd week6` again.

---

# Part B – Your first tiny Python file programs

## Warm-up 1 – Save your first word (2 minutes)

Open `week6/demo.py`. Type **exactly** this:

```python
with open("demo.txt", "w") as file:
    file.write("Hello")
```

**Run it.** Now find and open `demo.txt` in the file explorer (refresh the folder if needed).

**Expected file contents:**

```text
Hello
```

**What each part means:**

| Code | In simple English |
|---|---|
| `open("demo.txt", "w")` | Open a file for **writing** (`w`). Create it if it doesn't exist. |
| `with ... as file:` | Give the opened file a name and close it automatically afterward. |
| `file.write("Hello")` | Put the text `Hello` into the file. |
| Four spaces before `file.write` | This line belongs to the `with` block. |

**Check yourself:** Was `Hello` printed in the terminal? **No** – it was written **into the file**.

## Warm-up 2 – Read what you saved (2 minutes)

**Replace** the code in `demo.py` with:

```python
with open("demo.txt", "r") as file:
    message = file.read()

print(message)
```

**Expected terminal output:**

```text
Hello
```

`r` means **read**. `read()` gets the text from the file. `print()` shows it in the terminal.

**Try it:** Change `Hello` inside `demo.txt` to your own name and run again.

## Warm-up 3 – Add text without deleting the old text (2 minutes)

**Replace** `demo.py` with:

```python
with open("demo.txt", "a") as file:
    file.write("\nWelcome to Python")
```

Open `demo.txt` again. You should see:

```text
Hello
Welcome to Python
```

`a` means **append** (add at the end). `\n` means **move to a new line**.

> **Important:** Running the append program twice adds the message twice. To restart, edit `demo.txt` back to `Hello`.

### Choose the right mode

| Mode | Meaning | Remember |
|---|---|---|
| `"r"` | Read an existing file | File must exist |
| `"w"` | Write | **Replaces** old contents; creates a new file if needed |
| `"a"` | Append | **Keeps** old contents; adds at the end |
| `"x"` | Create new | Gives an error if the file exists |

## Warm-up 4 – Read only the first 5 characters (2 minutes)

```python
with open("demo.txt", "r") as file:
    print(file.read(5))
```

**Expected output:** `Hello` (if the file still starts with `Hello`).

**Try it:** Change `5` to `2`. What appears? `He`.

## Warm-up 5 – Read one line (2 minutes)

```python
with open("demo.txt", "r") as file:
    first_line = file.readline()

print(first_line.strip())
```

`readline()` reads one line. `strip()` removes surrounding whitespace including the newline at the end.

## Warm-up 6 – Read every line with a loop (3 minutes)

```python
with open("demo.txt", "r") as file:
    for line in file:
        print("Found:", line.strip())
```

**Example output:**

```text
Found: Hello
Found: Welcome to Python
```

**Connect to last week:** `for line in file` is similar to `for item in my_list`: it processes one item at a time.

### Stop and check

Before moving on, can you explain these three lines in your own words?

```python
with open("demo.txt", "r") as file:
    text = file.read()
print(text)
```

If yes, you're ready for the official activities.

---

# Part C – Official TXT lab activities (step-by-step)

## TXT Activity 1 – Where am I? (Current Working Directory)

**Real-world example:** Before looking for an assignment on your laptop, you need to know which folder you are in.

**Create:** `week6/txt_file_tasks.py`.

**Step 1: First try just two lines:**

```python
import os
print(os.getcwd())
```

`os` is a built-in module for working with operating-system features. `getcwd()` means **get current working directory**.

**Step 2: See what's in that folder:**

```python
import os
print(os.listdir())
```

**Step 3: Now complete the official task.** Create a function `cwd()` that displays the current directory and its contents. Create another function named `run()` that displays `Processing...` and calls `cwd()`.

<details>
<summary>Show the solution – TXT Activity 1</summary>

```python
import os


def cwd():
    path = os.getcwd()
    print(f"The current working directory is {path}")
    print("The directory contains the following files:")
    for filename in os.listdir(path):
        print(filename)


def run():
    print("Processing...")
    cwd()


if __name__ == "__main__":
    run()
```

**Explanation:** `os.getcwd()` finds the folder; `os.listdir(path)` lists its items; `for` displays each item.

**Example output (your actual path and file list will differ):**

```text
Processing...
The current working directory is /Users/student/project/week6
The directory contains the following files:
txt_file_tasks.py
demo.py
library.txt
```
</details>

## TXT Activity 2 – The university library (Reading a file)

**Real-world example:** A library keeps a simple text file listing its different sections.

**Step 1: In `week6`, create a TEXT file called `library.txt`.** Add these exact lines and save:

```text
The Law Section
The Art Section
The Technology Section
The History Section
```

**Step 2: Try reading the whole file first.** Add this temporary code to `txt_file_tasks.py` and run it:

```python
with open("library.txt", "r") as file:
    print(file.read())
```

**Step 3: Try reading just five characters:**

```python
with open("library.txt", "r") as file:
    print(file.read(5))
```

Output: `The L`.

**Step 4: Try reading the first line:**

```python
with open("library.txt", "r") as file:
    print(file.readline().strip())
```

Output: `The Law Section`.

**Step 5: Official task.** In `txt_file_tasks.py`, create:

- `display_chars(file_path, number_of_chars)` – displays the requested number of characters.
- `display_line(file_path)` – displays the first line.
- `display_text(file_path)` – displays the complete file.
- `run_task2()` – calls all three with `library.txt`.

<details>
<summary>Show the solution – TXT Activity 2</summary>

```python
def display_chars(file_path, number_of_chars):
    with open(file_path, "r", encoding="utf-8") as file:
        print(f"The first {number_of_chars} characters are:")
        print(file.read(number_of_chars))


def display_line(file_path):
    with open(file_path, "r", encoding="utf-8") as file:
        print("The first line is:")
        print(file.readline().strip())


def display_text(file_path):
    with open(file_path, "r", encoding="utf-8") as file:
        print("The full text is:")
        print(file.read())


def run_task2():
    display_chars("library.txt", 5)
    print()
    display_line("library.txt")
    print()
    display_text("library.txt")


if __name__ == "__main__":
    run_task2()
```

Expected (the complete content follows the first two examples):

```text
The first 5 characters are:
The L

The first line is:
The Law Section

The full text is:
The Law Section
The Art Section
The Technology Section
The History Section
```

**Explanation:** The three functions use the same file but three different ways of reading it: `read(n)`, `readline()`, and `read()`.
</details>

## TXT Activity 3 – Check each library section (Reading line by line)

**Step 1: Start small.** Run this using the `library.txt` you already made:

```python
with open("library.txt", "r") as file:
    for line in file:
        print(line.strip())
```

**Step 2: Change the `print` line:**

```python
print(f"Looked in {line.strip()}")
```

**Step 3: Official task.** Create `search(file_path)` to print `Searching...`, inspect each line, and print `...Done!`. Create `run_task3()` to call it.

<details>
<summary>Show the solution – TXT Activity 3</summary>

```python
def search(file_path):
    print("Searching...")
    with open(file_path, "r", encoding="utf-8") as file:
        for line in file:
            print(f"Looked in {line.strip()}")
    print("...Done!")


def run_task3():
    search("library.txt")


if __name__ == "__main__":
    run_task3()
```

```text
Searching...
Looked in The Law Section
Looked in The Art Section
Looked in The Technology Section
Looked in The History Section
...Done!
```

**Explanation:** The `for` loop automatically visits each line, no matter how many sections are in the file.
</details>

## TXT Activity 4 – Organise the books (Read → decide → save)

**Real-world example:** A librarian wants section headings first and book titles underneath.

**Step 1: Create `week6/books.txt`** and paste:

```text
Section: The Law Section
The Magna Carta
Section: The Technology Section
How to build a robot
How to build a flying car
Section: The History Section
The history of everything
```

**Step 2: Test just one condition before doing file handling:**

```python
line = "Section: The Law Section"
print(line.startswith("Section"))   # True
```

**Step 3: Use the condition with a line-by-line loop:**

```python
with open("books.txt", "r") as file:
    for line in file:
        if line.startswith("Section"):
            print("HEADING:", line.strip())
        else:
            print("BOOK:", line.strip())
```

**Step 4: Official task.** Make `search_books(file_path)` collect headings and book titles separately and return the combined text. Make `save(file_path, data)` write the result. `run_task4()` calls both and creates `section-books.txt`.

<details>
<summary>Show the solution – TXT Activity 4</summary>

```python
def search_books(file_path):
    print("Searching...")
    sections = ""
    books = "Books:\n"

    with open(file_path, "r", encoding="utf-8") as file:
        for line in file:
            text = line.strip()
            if text.startswith("Section"):
                sections += text + "\n"
            else:
                books += text + "\n"

    print("Done!")
    return sections.rstrip("\n") + "\n\n" + books


def save(file_path, data):
    print("Saving...")
    with open(file_path, "w", encoding="utf-8") as file:
        file.write(data)
    print("Done!")


def run_task4():
    data = search_books("books.txt")
    save("section-books.txt", data)


if __name__ == "__main__":
    run_task4()
```

**Expected contents of `section-books.txt`:**

```text
Section: The Law Section
Section: The Technology Section
Section: The History Section

Books:
The Magna Carta
How to build a robot
How to build a flying car
The history of everything
```

**Explanation:** `startswith()` separates section headings from book titles. The `return` passes the result to `save()`, which creates a different file. `books.txt` remains unchanged.
</details>

> **For all TXT activities:** Keep your previous function definitions in `txt_file_tasks.py`, but use **only one** `if __name__ == "__main__":` block at the bottom. Change that block to call the activity you're currently testing: `run()`, `run_task2()`, `run_task3()`, or `run_task4()`. Do not copy multiple main blocks from solutions into the same file.

---

# Part D – CSV files: start with the table, then add Python

## 4. What is a CSV file?

A `.csv` file is a table stored as plain text. The **comma** separates the columns.

| id | name | colour |
|---|---|---|
| 1 | Shirt | Mercury |
| 2 | Coat | Boulder |
| 3 | Trousers | Black |

It looks like this when opened as text:

```csv
id,name,colour
1,Shirt,Mercury
2,Coat,Boulder
3,Trousers,Black
```

**Step 1: Create `week6/clothing.csv`.** Paste those four lines and save.

**Step 2: Create `week6/csv_tasks.py`.** Use the same `week6` working directory.

### CSV warm-up 1 – View rows as Python lists

```python
import csv

with open("clothing.csv", "r", newline="", encoding="utf-8") as file:
    reader = csv.reader(file)
    for row in reader:
        print(row)
```

**Output:**

```text
['id', 'name', 'colour']
['1', 'Shirt', 'Mercury']
['2', 'Coat', 'Boulder']
['3', 'Trousers', 'Black']
```

**Connection to Week 5:** A CSV row is returned as a **list of strings**. `row[0]` is the ID, `row[1]` is the clothing name, and `row[2]` is the colour.

### CSV warm-up 2 – Print only the names

```python
import csv

with open("clothing.csv", "r", newline="", encoding="utf-8") as file:
    reader = csv.reader(file)
    next(reader)  # Skip headings
    for row in reader:
        print(row[1])
```

Output: `Shirt`, `Coat`, and `Trousers` on separate lines.

> `import csv` uses Python's **built-in** CSV module. Do not run `pip install csv`.

---

## CSV Activity 1 – Display all the clothing data

**Official task:** Create `read_csv(file_path)` to print headings and each remaining row. Create `run_task1()` to call it.

**Hints:** Start with the first CSV warm-up; `next(reader)` takes the first row (the headings) and the loop then processes the rest.

<details>
<summary>Show the solution – CSV Activity 1</summary>

```python
import csv


def read_csv(file_path):
    with open(file_path, "r", newline="", encoding="utf-8") as file:
        reader = csv.reader(file)
        headings = next(reader)
        print("Headings:")
        print(headings)
        print("Values:")
        for values in reader:
            print(values)


def run_task1():
    read_csv("clothing.csv")


if __name__ == "__main__":
    run_task1()
```

```text
Headings:
['id', 'name', 'colour']
Values:
['1', 'Shirt', 'Mercury']
['2', 'Coat', 'Boulder']
['3', 'Trousers', 'Black']
```

**Explanation:** `next(reader)` reads the headers once; `for values in reader` reads the remaining records.
</details>

## CSV Activity 2 – Extract clothing names

**Official task:** Create `extract(file_path)` that prints `Extracting...`, skips the headings, collects names in a string with `\n` after each name, then displays the names. Create `run_task2()`.

**Beginner hint:** Inside the loop use `names += values[1] + "\n"`.

<details>
<summary>Show the solution – CSV Activity 2</summary>

```python
import csv


def extract(file_path):
    print("Extracting...")
    names = ""

    with open(file_path, "r", newline="", encoding="utf-8") as file:
        reader = csv.reader(file)
        next(reader)  # Ignore headings
        for values in reader:
            names += values[1] + "\n"

    print("Done! The extracted items are:")
    print(names, end="")


def run_task2():
    extract("clothing.csv")


if __name__ == "__main__":
    run_task2()
```

```text
Extracting...
Done! The extracted items are:
Shirt
Coat
Trousers
```

**Explanation:** Index `1` means the second column, `name`. We add a newline so every name prints on its own line.
</details>

## CSV Activity 3 – Add two clothing items to a CSV file

**Real-world example:** A shop employee adds a new skirt and hat to a product inventory.

**Step 1: Create `week6/exported_items.csv`** with the same original four lines as `clothing.csv`:

```csv
id,name,colour
1,Shirt,Mercury
2,Coat,Boulder
3,Trousers,Black
```

**Step 2: Try appending just ONE row (no functions yet).** Add this temporary code to `csv_tasks.py` and run once:

```python
import csv

with open("exported_items.csv", "a", newline="", encoding="utf-8") as file:
    writer = csv.writer(file)
    writer.writerow([4, "Skirt", "Cyan"])
```

Open the CSV file. You'll see a new line: `4,Skirt,Cyan`.

**Step 3: Reset `exported_items.csv` to the original three clothing rows before attempting the full task.** Otherwise your full task will append duplicate entries.

**Step 4: Official task.** Create `export(file_path, number_of_items)` which prompts for ID, name, and colour in a loop, then adds the values to the CSV file. Create `run()` that calls it with 2 items.

<details>
<summary>Show the solution – CSV Activity 3</summary>

```python
import csv


def export(file_path, number_of_items):
    print("Exporting...")

    with open(file_path, "a", newline="", encoding="utf-8") as file:
        writer = csv.writer(file)

        for count in range(number_of_items):
            item_id = input("Please enter the item id:\n")
            item_name = input("Please enter the item name:\n")
            item_colour = input("Please enter the item colour:\n")

            writer.writerow([item_id, item_name, item_colour])

    print("Done!")


def run():
    export("exported_items.csv", 2)


if __name__ == "__main__":
    run()
```

**Example inputs:**

```text
4
Skirt
Cyan
5
Hat
Red
```

**Expected `exported_items.csv` after one run:**

```csv
id,name,colour
1,Shirt,Mercury
2,Coat,Boulder
3,Trousers,Black
4,Skirt,Cyan
5,Hat,Red
```

**Explanation:** `"a"` keeps existing records; `writer.writerow(...)` appends one CSV row on every iteration. `newline=""` avoids CSV newline problems on different operating systems.
</details>

> **For all CSV activities:** Keep just one `import csv` at the top and one `if __name__ == "__main__":` block at the bottom of `csv_tasks.py`. Change the main-block function call to `run_task1()`, `run_task2()`, or `run()` as you move through the activities. Don't replace functions you still need.

---

# Part E – Common mistakes and how to fix them

| What you see | Most likely reason | Fix |
|---|---|---|
| `FileNotFoundError` | Python is running in a different working directory | Check `import os; print(os.getcwd())`; use the `week6` working directory or adjust the file path |
| `IndentationError` | The code inside `with`, `for`, `if` or `def` isn't indented consistently | Use four spaces for each level |
| `NameError: csv is not defined` | You forgot `import csv` | Add `import csv` at the top |
| Your TXT file lost its old contents | You used `"w"` | Use `"a"` if you want to keep and add to the file |
| Duplicate lines in exported CSV | The export program ran more than once | Reset the CSV to the original three rows before retrying |
| `IndexError` while reading CSV | A row doesn't contain enough columns | Check the CSV contents; make sure each sample row has three values |

**Optional safer file paths (after you've mastered the basics):** If PyCharm's working directory keeps changing, use this pattern to locate a file in the same folder as your Python script:

```python
from pathlib import Path
file_path = Path(__file__).resolve().parent / "library.txt"
with open(file_path, "r", encoding="utf-8") as file:
    print(file.read())
```

This is an **extension**, not required for the seven original exercises.

---

# Part F – Test yourself (answers below)

1. What is the difference between `"w"` and `"a"`?
2. What is the difference between `file.write()` and `print()`?
3. What does `file.read(5)` do?
4. Why is `with open(...)` useful?
5. In a CSV row `['2', 'Coat', 'Boulder']`, what does `row[1]` return?
6. What does `next(reader)` do when used at the start of our CSV activities?
7. Why could running the export program twice produce duplicate items?

<details>
<summary>Reveal quick answers</summary>

1. `"w"` overwrites; `"a"` appends.
2. `write()` saves content to a file; `print()` displays to the terminal by default.
3. Reads five characters from the current position in a text file.
4. It closes the file automatically when the block ends.
5. `'Coat'`.
6. Reads the next CSV row; in our files, this is the header row.
7. Append mode adds new rows every time you run it.
</details>

---

# Part G – Finish the lab and upload your work

**Your Week 6 folder should now include:**

```text
week6/
├── demo.py
├── demo.txt
├── txt_file_tasks.py
├── library.txt
├── books.txt
├── section-books.txt
├── csv_tasks.py
├── clothing.csv
└── exported_items.csv
```

In PyCharm's terminal, navigate to your **Git repository root** (the folder containing `week6`) and run:

```bash
git status
git add week6/
git commit -m "Completed Week 6 Python file handling lab"
git push
```

**Final checklist**

- [ ] I created a TXT file with `"w"` and opened it to see the saved text.
- [ ] I read the file with `"r"`.
- [ ] I appended a new line with `"a"`.
- [ ] I can explain what the current working directory means.
- [ ] I completed the four official TXT activities.
- [ ] I completed the three official CSV activities.
- [ ] I checked the new content in `section-books.txt` and `exported_items.csv`.
- [ ] I committed and pushed my Week 6 work to GitHub.

**Well done:** You have moved from one line of file-writing code to building small programs that read, organise and export data. This is the same basic workflow used in reporting, inventory systems and data processing.

*Learning material adapted for QHO444 teaching from the supplied Week 6 seminar activities. Examples have been broken into smaller steps for beginners.*
