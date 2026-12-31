# Library Loan Module – Unit Testing Project

## Project Overview

This project demonstrates Python unit testing using the built-in unittest framework.

The fictional library-loan module includes functions for calculating due dates, checking borrowing limits, calculating late returns and generating shelf codes.

## Technologies Used

- Python 3
- unittest
- Visual Studio Code

## How to Run

Open the project folder in VS Code and execute:

```bash
python -m unittest -v
```

## Tests Implemented

1. Due date calculation.
2. Shelf code generation.
3. Borrowing below the maximum limit.
4. Borrowing at the maximum limit.
5. Negative borrowing count raises ValueError.
6. Late book return.
7. On-time book return.
8. Early book return.

## Bug Found and Fixed

The original can_borrow() function used the less-than-or-equal-to operator (<=).

This allowed a member who already had three books to borrow another book.

The condition was changed to:

```python
return current_loans < MAX_LOANS
```

This ensures that members can hold a maximum of three books.

## Final Test Result

All 8 unit tests passed successfully.

Command:

```bash
python -m unittest -v
```

## What I Learned

I learned how to write unit tests, test boundary conditions, use assertRaises() for exception handling and identify bugs through failing tests.