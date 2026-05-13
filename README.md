This project implements a solver for **Futoshiki**, a Japanese puzzle game similar to Sudoku but with an added twist: inequality constraints ($<$ or $>$) between adjacent cells. The solver uses **Constraint Satisfaction Problem (CSP)** techniques to efficiently find a valid solution for boards of various sizes.

### Project Overview: Futoshiki Solver

The board is represented as a grid where each cell must contain a number from $1$ to $n$ (the board's side length). The solver must ensure that:

* **Row/Column Uniqueness**: Each number appears exactly once in every row and column.
* **Inequality Constraints**: Adjacent cells separated by a $<$ or $>$ must satisfy that mathematical relationship.

### Solving Strategy

I implemented two core Artificial Intelligence algorithms to solve these puzzles efficiently:

1. **Backtracking Search**: A recursive algorithm that tries to assign values to empty cells one by one. If it reaches a state where a cell cannot be filled without breaking a rule, it "backtracks" to the previous step and tries a different number.
* **Heuristic (MRV)**: The solver uses the **Minimum Remaining Values (MRV)** approach to choose the next cell to fill. It picks the cell with the fewest possible legal numbers left in its domain, which helps prune the search tree faster.


2. **Forward Checking**: Every time a number is placed, the solver immediately looks at all "neighboring" empty cells in the same row or column, as well as those affected by inequalities. It removes the newly placed number (and any numbers that would violate an inequality) from their list of possible values.

### How to Use

You can run the solver for a single puzzle string or a batch of puzzles from a file:

* **Single Board**:
```bash
python futoshiki.py <input_string>

```


* **Batch Mode**:
```bash
python futoshiki.py

```


*This will read from `futoshiki_start.txt` and save the results to `output.txt`.*

The script also provides **performance statistics**, including the minimum, maximum, and mean runtime across all boards solved, helping you evaluate the efficiency of the search.

---

### Requirements

* **Python 3**
* **NumPy**