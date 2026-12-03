# BODMAS Calculator

CLI & UI BODMAS-CALCULATOR

A calculator that evaluates arithmetic expressions using BODMAS (also known as BIDMAS or PEMDAS) order of operations. It is available as a command-line tool and as a web application.

**Live demo:** https://calculator-thobad.vercel.app

## Features

- Evaluates expressions with correct operator precedence
- Supports brackets for grouping, including nested brackets
- Command-line interface for quick calculations in a terminal
- Web interface for use in a browser
- Serverless API that powers the web interface

## Order of Operations

Expressions are evaluated in this order:

1. **B**rackets `( )`
2. **O**rders (exponents and roots)
3. **D**ivision and **M**ultiplication, from left to right
4. **A**ddition and **S**ubtraction, from left to right

For example, `2 + 3 * 4` evaluates to `14`, not `20`.

## Project Structure

```
calculator/
├── api/               # Serverless API endpoints used by the web app
├── templates/         # HTML templates for the web interface
├── calculator.py      # Core calculator logic and command-line interface
├── requirements.txt   # Python dependencies
├── .gitignore         # Files excluded from version control
└── README.md
```

## Prerequisites

- Python 3.8 or newer

## Installation

1. Clone the repository:

   ```bash
   git clone https://github.com/TH00BAD/calculator.git
   cd calculator
   ```

2. Create and activate a virtual environment (recommended):

   ```bash
   python3 -m venv venv
   source venv/bin/activate        # macOS / Linux
   venv\Scripts\activate           # Windows
   ```

3. Install the dependencies:

   ```bash
   pip install -r requirements.txt
   ```

## Usage

### Command-Line Interface

Run the calculator script:

```bash
python calculator.py
```

Enter an expression and press Enter to see the result:

```
> 2 + 3 * (4 - 1)
11
```

### Web Interface

Open the hosted version at https://calculator-thobad.vercel.app, or run it locally following the instructions in the project's web setup.

## Deployment

The web interface is deployed on Vercel. The `api/` directory contains the serverless functions, and the `templates/` directory contains the front-end pages.

## Troubleshooting

| Symptom | Cause | Resolution |
|---------|-------|------------|
| `ModuleNotFoundError` | Dependencies are not installed | Activate the virtual environment and run `pip install -r requirements.txt` |
| Unexpected result | Operator precedence or missing brackets | Add brackets to make the intended order explicit |
| `SyntaxError` or invalid input | Malformed expression | Check for unmatched brackets and consecutive operators |

## License

This project is licensed under the MIT License.
