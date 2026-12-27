# Library Manager

A small command-line program for a campus library that lends books, magazines and DVDs.

## How to run

```
python3 main.py      # on Windows: python main.py
```

## Files

- `models.py`: the abstract `LibraryItem` parent class, its children `Book`, `Magazine` and `DVD`, and the `Member` class.
- `main.py`: a demo of every feature: borrowing, returning, error handling, late fees, the shared item counter and encapsulation.

## Reflection

> The deliverables section was not available when this was written. Replace the three
> question headings below with the exact questions from the brief.

### 1. Why are `__available` and `__borrowed` private, and what happens if you access them from outside?

The two leading underscores make Python rename these attributes inside the class (to `_LibraryItem__available` and `_Member__borrowed`). Code outside the class that writes `item.__available` gets an `AttributeError`, which `main.py` shows. The only way to change availability is through `mark_borrowed()` and `mark_returned()`. The only way to change a member's list is through `borrow()` and `return_item()`. Those methods do the checks: a taken item cannot be borrowed again, a member cannot go over the limit, and nobody can return an item they never borrowed. If outside code could edit these values directly, it could skip the checks and leave the data inconsistent, for example an item marked available while it sits on a member's list. `borrowed_titles()` returns a new list of titles, so callers can read what a member has without getting the private list itself.

### 2. How does the program show polymorphism?

`Book`, `Magazine` and `DVD` each define their own `late_fee()` and `describe()`. In `main.py` one loop goes over a mixed list and calls `item.late_fee(3)` on each item. There is no `if` on the type. Python runs the right version for each object, so the fees come out as Rs 6, Rs 3 and Rs 15. Adding a new item type means writing one new class, and the loop stays the same.

### 3. Why is `LibraryItem` abstract, and what does `total_items` show?

Every library item is a book, a magazine or a DVD. A plain "item" has no daily rate, so it makes no sense to create one. Marking `late_fee()` with `@abstractmethod` means Python refuses `LibraryItem("x", 1)` with a `TypeError`. It also forces every child class to supply its own fee rule, so no child can quietly forget it. The common parts (title, ID, availability) live in the parent, so each child adds only what is different about it. `total_items` is a class attribute: one value shared by every object, not one copy per object. Each constructor adds 1 to it through `LibraryItem.total_items`, so it counts every item created, of any type.
