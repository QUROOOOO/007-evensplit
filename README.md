# EvenSplit (`007-evensplit`)

Zero-dependency Python CLI and terminal UI that tracks shared group expenses and reduces messy debts into the fewest direct payments.

## Features
- **Greedy Minimum Cash-Flow Settlement:** Computes each member's net balance (`paid - consumed`) and simplifies cyclic debts into minimal direct transfers, with rounding remainder balancing.
- **Interactive Quantity Stepper & Inline Math:** Track item quantities and split bills across any subset of group members.
- **Full Edit & Audit Engine:** Rename groups/members (cascades across past bills), edit/delete expenses, and browse chronological logs.
- **Saved Bill Hub:** Auto-persists groups as JSON under `saved_bills/` and `data.json`.
- **Standard Library Only:** Zero third-party packages required.

## Project Structure
```text
007-evensplit/
├── engine.py          # Balance calculations & greedy debt minimization
├── data_manager.py    # JSON persistence & saved bill loader
├── tui.py             # ANSI alternate-screen terminal UI & keystroke handling
├── main.py            # Interactive state controller & menus
└── test_evensplit.py  # Automated unit test suite
```

## Quick Start
> **Note:** Uses `msvcrt` for interactive arrow-key input — currently supports **Windows** terminals (PowerShell / Windows Terminal / CMD).

```powershell
python main.py
# Or use the included launcher:
.\evensplit.ps1
```

## Run Tests
```powershell
python -m unittest test_evensplit.py
```

## Hygiene Note
Keep personal trip data out of Git — add `saved_bills/*.json` and `data.json` to `.gitignore` and remove committed sample bills (`kanak_bday.json`, `outingggg.json`).

## License
MIT (add `LICENSE` file in GitHub UI).
