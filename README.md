# My Python Calculator Project

A sample Python project with virtual environment setup.

## Setup Instructions

1. Clone the repository
2. Create virtual environment: `python -m venv venv`
3. Activate virtual environment:
   - Windows: `venv\Scripts\activate`
   - macOS/Linux: `source venv/bin/activate`
4. Install dependencies: `pip install -r requirements.txt`
5. Run the application: `python src/main.py`
6. Run tests: `python -m pytest tests/`

## Project Structure

- `src/`: Source code directory
- `tests/`: Test files
- `requirements.txt`: Project dependencies
- `venv/`: Virtual environment (not tracked in git)

## Development

- Code formatting: `black src/ tests/`
- Linting: `flake8 src/ tests/`
- Type checking: `mypy src/`
