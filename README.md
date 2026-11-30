##A daily log of what I learn on my machine learning journey.

| Day | Topic | Concepts | Task | Resources |
|-----|-------|----------|------|-----------|
| Day 1 | Git, GitHub & Dev Environment | Repositories, commits, branches | Set up 100-days-of-ml repo and push README.md | [Kevin Stratvert: How to Use Git and GitHub (YouTube)](https://www.youtube.com/watch?v=tRZGeaHPoaw) |
| Day 2 | Python Basics: Data Types & Control | Lists, dicts, conditionals, loops | Build a CLI tool to log study hours | [Kevin Stratvert: How to Start Programming in Python for Beginners (YouTube)](https://www.youtube.com/watch?v=b093aqAZiPU), [python.py](python.py) |
| Day 3 | Python Functions & Modules | Parameters, return values, importing modules | Write modular text processing functions | [Real Python: Defining Your Own Python Function](https://realpython.com/defining-your-own-python-function/), [Python docs: Modules](https://docs.python.org/3/tutorial/modules.html), [Functions and modules (University of Southampton)](https://www.southampton.ac.uk/~fangohr/teaching/python/book/html/07-functions-modules.html) |
| Day 4 | NumPy Fundamentals | Arrays, indexing, slicing, basic operations | Statistical analysis of a numerical array | [NumPy: the absolute basics for beginners](https://numpy.org/doc/stable/user/absolute_beginners) |
| Day 5 | Intro to Pandas DataFrames | Series, DataFrames, indexing, filtering | Load a CSV and extract subset statistics | [10 minutes to pandas](https://pandas.pydata.org/docs/user_guide/10min.html) |
| Day 6 | Data Cleaning with Pandas | Missing values, duplicates, type conversions | Clean a raw, messy customer dataset | [pandas: Working with missing data](https://pandas.pydata.org/pandas-docs/version/2.1/user_guide/missing_data.html), [Pluralsight: Data Cleaning](https://www.pluralsight.com/guides/data-cleaning) |


## Day 2 Notes: Python Basics

### Data types

```python
hours = 2.5            # float (decimal number)
sessions = 3           # int (whole number)
project = "ml"         # str (text)
done = True            # bool (True or False)
```

### Lists: ordered collections you can change

```python
entries = []                  # empty list
entries.append(2.5)           # add an item
entries.append(1.0)
print(entries[0])             # first item -> 2.5
print(len(entries))           # number of items -> 2
print(sum(entries))           # total -> 3.5
```

### Dictionaries: key and value pairs

```python
entry = {"date": "2026-11-30", "hours": 2.5, "project": "ml"}
print(entry["hours"])             # get a value -> 2.5
entry["note"] = "Learned lists"   # add or update a key
print(entry.get("tags", "none"))  # safe lookup with a default
```

### Conditionals: making decisions

```python
if hours <= 0 or hours > 24:
    print("Invalid hours")
elif hours >= 4:
    print("Deep work session")
else:
    print("Logged")
```

### Loops: repeating work

```python
# for loop: go through every item
for e in entries:
    print(e)

# build totals per project with a dictionary
totals = {}
for e in all_entries:
    totals[e["project"]] = totals.get(e["project"], 0) + e["hours"]

# while loop: repeat until a condition changes
count = 0
while count < 3:
    count += 1
```

### How the study hours CLI uses these

| Concept | In python.py |
|---------|--------------|
| Lists | The list of logged entries, filtered with list comprehensions |
| Dictionaries | Per-project totals and saving data as JSON |
| Conditionals | Validating hours and dates, filtering by period |
| Loops | Printing each entry and adding up hours |

### Key takeaways

- A list keeps things in order, and a dictionary looks things up by name.
- Check input with `if` before using it, so bad data gives a clear error instead of a crash.
- Loops plus dictionaries are a simple way to group and total data, which is useful later for data analysis and ML.

---

## Study Hours Logger (python.py)

```bash
python python.py add 2.5 -p "100-days-machine-learning" -n "Learned lists and dicts"
python python.py list --period week
python python.py summary --period month
python python.py delete 3
```

Entries are saved as JSON in `~/.log_hours.json`. Requires Python 3.10