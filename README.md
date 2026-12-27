# Campus Library Manager

A small library program that lends books, magazines and DVDs. Run it with `python3 main.py` (Python 3.12 or later, no external packages).

## 1. Why is LibraryItem abstract, and what happens if DVD forgets to write late_fee()?

`LibraryItem` is abstract because it only holds what all items share, and a general "item" has no late fee rate of its own. Marking `late_fee()` with `@abstractmethod` makes every child class write its own version. If `DVD` forgets it, Python raises a `TypeError` as soon as we try to create a DVD object.

## 2. What happens when you read item.__available from outside the class, and why do we use is_available() instead?

Python raises an `AttributeError`, because a name starting with two underscores is stored under a different name (`_LibraryItem__available`). We use `is_available()` because it lets other code read the value without changing it. The value is meant to change only through `mark_borrowed()` and `mark_returned()`.

## 3. What is the difference between LibraryItem.total_items and self.title?

`LibraryItem.total_items` is a class attribute, so there is one copy shared by all items, and it goes up by 1 each time an item is created. `self.title` is an instance attribute, so each object has its own title. Changing one item's title does not affect any other item.
