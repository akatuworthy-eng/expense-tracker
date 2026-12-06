# Expense Tracker

A small command-line expense tracker written in Python. It lets you record expenses, review the entries during the current session, and calculate their total in Nigerian naira (₦).

## Requirements

- Python 3
- No third-party packages

## Run

From the repository directory, run:

```bash
python3 expense.py
```

## Menu

Choose an option when prompted:

| Option | Action |
| --- | --- |
| `1` | Add an expense by entering a description and amount |
| `2` | View expenses recorded in the current session |
| `3` | Show the total of the current session's expenses |
| `q` | Quit the program |

Descriptions cannot be empty. Amounts must be numeric and greater than zero.

## Data storage

Expenses are kept in memory while the program is running. They are **not saved to a file or database**, so the list is cleared when you quit the program.
