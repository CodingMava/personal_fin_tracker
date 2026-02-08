# How to Run the Finance Project

This project is a Django application configured with a custom structure.

## Quick Start (All Commands)

Run these commands in your terminal to get started immediately:

```bash
cd c:\Users\11231\OneDrive\Desktop

python -m venv .venv
.venv\Scripts\activate

pip install django djangorestframework dj-database-url

python manage.py migrate

python manage.py runserver
```

Then open [http://127.0.0.1:8000/](http://127.0.0.1:8000/) in your browser.

## Detailed Instructions

### Prerequisites
- Python 3.8+
- pip

### Features
- **Dashboard**: Overview of your finances.
- **Income/Expenses**: Track your transactions.
- **Budgets**: Set and monitor budget limits.
- **Reports**: Visual charts of your spending.
- **Google OAuth**: Supported if configured in `settings.py`.

### Note on Project Structure
- `manage.py` and `settings.py` are in the root.
- Core logic is in `finance/__init__.py`.
