# Command-Line Calculator (Module 3 — IS601)

A robust command-line calculator built in Python using a **REPL (Read-Eval-Print Loop)** interface. The project demonstrates best practices in code organization, error handling, parameterized testing with `pytest`, and continuous integration via GitHub Actions with **100% test coverage enforcement**.

---

## Features

- **REPL Interface** — continuous interactive loop that accepts commands until the user types `exit`.
- **Arithmetic Operations** — addition, subtraction, multiplication, and division.
- **Input Validation** — gracefully handles malformed input (wrong number of arguments, non-numeric values).
- **Error Handling** — division by zero produces a clear message instead of crashing.
- **100% Test Coverage** — enforced by both `pytest-cov` locally and GitHub Actions in CI.

---

## Project Structure

```
.
├── .github/
│   └── workflows/
│       └── python-tests.yml      # GitHub Actions CI pipeline
├── app/
│   ├── __init__.py
│   ├── calculator/
│   │   └── __init__.py           # REPL calculator logic
│   └── operations/
│       └── __init__.py           # Operations class (add, subtract, multiply, divide)
├── tests/
│   ├── __init__.py
│   ├── conftest.py
│   ├── test_calculator.py        # REPL integration tests
│   └── test_operations.py        # Parameterized unit tests for each operation
├── main.py                       # Application entry point
├── pytest.ini                    # Pytest configuration
├── requirements.txt              # Python dependencies
└── README.md
```

---

## Prerequisites

- **Python 3.10+**
- **Git**

---

## Setup

### 1. Clone the repository

```bash
git clone <repository-url>
cd <repository-directory>
```

### 2. Create and activate a virtual environment

```bash
python3 -m venv venv
source venv/bin/activate        # macOS / Linux
venv\Scripts\activate.bat       # Windows
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

---

## Usage

Run the calculator:

```bash
python main.py
```

You will see a prompt where you can type commands in the format:

```
<operation> <num1> <num2>
```

### Supported operations

| Command    | Example           | Result |
|------------|-------------------|--------|
| `add`      | `add 5 3`        | 8.0    |
| `subtract` | `subtract 10 4`  | 6.0    |
| `multiply` | `multiply 3 7`   | 21.0   |
| `divide`   | `divide 20 5`    | 4.0    |

Type **`exit`** to quit the calculator.

### Example session

```
Welcome to the calculator REPL! Type 'exit' to quit
Enter an operation (add, subtract, multiply, divide) and two numbers, or 'exit' to quit: add 10 5
Result: 15.0
Enter an operation (add, subtract, multiply, divide) and two numbers, or 'exit' to quit: divide 9 0
Division by zero is not allowed.
Enter an operation (add, subtract, multiply, divide) and two numbers, or 'exit' to quit: multiply 4.5 2
Result: 9.0
Enter an operation (add, subtract, multiply, divide) and two numbers, or 'exit' to quit: exit
Exiting calculator...
```

---

## Testing

Run the full test suite with coverage:

```bash
python -m pytest
```

This uses the settings in `pytest.ini` which automatically measures coverage for the `app` package. To explicitly enforce the 100% threshold:

```bash
python -m pytest --cov=app --cov-report=term-missing --cov-fail-under=100
```

### Test breakdown

| File                        | What it tests                                                        |
|-----------------------------|----------------------------------------------------------------------|
| `tests/test_operations.py`  | Parameterized unit tests for `addition`, `subtraction`, `multiplication`, `division`, and division-by-zero |
| `tests/test_calculator.py`  | Integration tests for the REPL loop — valid operations, invalid input, unknown commands, and division by zero |

---

## Continuous Integration

The project includes a GitHub Actions workflow (`.github/workflows/python-tests.yml`) that runs automatically on every push and pull request to `main`/`master`.

**What the CI pipeline does:**

1. Checks out the code.
2. Sets up Python (tested across 3.10, 3.11, and 3.12).
3. Installs dependencies from `requirements.txt`.
4. Runs `pytest` with `--cov-fail-under=100` — the build **fails** if coverage drops below 100%.

---

## Design Decisions

- **DRY Principle** — all arithmetic is centralized in the `Operations` class; the REPL delegates to it.
- **Static Methods** — operations don't require instance state, so they are `@staticmethod` for clarity.
- **Separation of Concerns** — `app/operations` handles math; `app/calculator` handles the user interface loop.
- **Parameterized Tests** — `pytest.mark.parametrize` eliminates duplicate test functions while covering positive integers, negative numbers, floats, zeros, and error cases.

---

## License

See [LICENSE](LICENSE) for details.
