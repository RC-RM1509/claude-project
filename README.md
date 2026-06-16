# Spendly — Expense Tracker

A personal finance web app built with Flask that lets you log expenses, track spending patterns, and manage your budget.

## Tech Stack

- **Backend:** Python / Flask
- **Templating:** Jinja2
- **Frontend:** HTML, CSS, JavaScript
- **Database:** SQLite (via `database/db.py`)
- **Testing:** pytest, pytest-flask

## Project Structure

```
expense-tracker/
├── app.py               # Flask app and routes
├── database/
│   └── db.py            # Database helpers
├── static/
│   ├── css/style.css
│   └── js/main.js
├── templates/
│   ├── base.html
│   ├── landing.html
│   ├── login.html
│   └── register.html
└── requirements.txt
```

## Getting Started

**1. Create and activate a virtual environment:**

```bash
python3 -m venv menv
source menv/bin/activate
```

**2. Install dependencies:**

```bash
pip install -r requirements.txt
```

**3. Run the app:**

```bash
python app.py
```

The app runs at `http://localhost:5001`.

## Running Tests

```bash
pytest
```
