# Multi-Day Expense Tracker v2 (Improved)
A command-line expense tracker built with Python — the debugged and optimized version.
## About
This is the **improved version** of my first Python project. After building v1, I identified critical bugs and logic errors, then rewrote the program with cleaner architecture and correct calculations.
## Features
- Add daily expenses interactively
- Input validation (rejects invalid and negative inputs)
- Calculates total, average, highest, and lowest expenses
- Accurately counts days above and below average spending
- Handles edge case of zero expenses
- Clean separation of data collection and calculation
## Improvements Over v1
| Issue | v1 | v2 |
|-------|----|----|
| Invalid input handling | Crashes | Gracefully skips with `continue` |
| Negative expenses | Added to list | Rejected properly |
| Above/below average | Calculated mid-loop (wrong) | Calculated after all data collected (correct) |
| Highest/lowest | Recalculated via nested loop | Uses `max()`/`min()` built-ins |
| Zero expenses | Division by zero crash | Handled with early return |
| Code structure | Mixed collection + calculation | Separated into clear steps |
## Key Lessons Learned
1. **Separate data collection from calculation** — collect first, compute after
2. **Use Python built-ins** — `max()`, `min()`, `sum()`, `len()` are cleaner and faster
3. **Handle edge cases** — always consider empty input, invalid data, boundary conditions
4. **Variables in try/except** — variables created inside `try` may not exist if an exception occurs
## How to Run
```bash
python expense_tracker_v2.py
