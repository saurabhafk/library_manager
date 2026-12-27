# Library Manager

A small command-line program for a campus library that lends books, magazines and DVDs.

## How to run

```
python3 main.py      # on Windows: python main.py
```

## Files

- `models.py`: the abstract `LibraryItem` parent class, its children `Book`, `Magazine` and `DVD`, and the `Member` class.
- `main.py`: a demo of every feature: borrowing, returning, error handling, late fees, the shared item counter and encapsulation.
- `output.txt`: the full console output of the final run.

## Reflection

### 1. Why is `LibraryItem` abstract, and what happens if `DVD` forgets to write `late_fee()`?

`LibraryItem` is abstract because a plain "item" has no daily rate, so it only exists to hold what books, magazines and DVDs share. Python refuses to create one directly (`LibraryItem("x", 1)` raises a `TypeError`). If `DVD` forgot to write `late_fee()`, creating a DVD would raise `TypeError: Can't instantiate abstract class DVD without an implementation for abstract method 'late_fee'`, so the mistake shows up straight away instead of as a wrong fee later.

### 2. What happens when you read `item.__available` from outside the class, and why do we use `is_available()` instead?

Reading it raises `AttributeError: 'Book' object has no attribute '__available'`. Python renames double-underscore attributes inside a class (to `_LibraryItem__available`), so outside code cannot reach them by that name. We use `is_available()` so other code can read the value but can only change it through `mark_borrowed()` and `mark_returned()`, and no outside code can make an item available while a member still has it.

### 3. What is the difference between `LibraryItem.total_items` and `self.title`?

`LibraryItem.total_items` is a class attribute: one value shared by every item, which counts how many items have been created (3 in the demo). `self.title` is an instance attribute: each object has its own copy, so the book, the magazine and the DVD each have a different title.
