# Examination Management Portal (EMP)

A simple, clean Flask + SQLite + Bootstrap 5 web application for managing courses, examinations, examiner slots, student bookings, and rubric-based evaluations.

## Project Structure
```text
MAD1/
├── app.py              # Main Flask application, DB initialization, and all routes
├── models.py           # SQLAlchemy SQLite database models
├── requirements.txt    # Python dependencies
├── static/
│   └── style.css       # Custom CSS
└── templates/          # Flat Jinja2 HTML templates (Bootstrap 5)
```

## Setup & Run
1. Activate virtual environment:
   ```powershell
   .\venv\Scripts\Activate.ps1
   ```
2. Install dependencies:
   ```powershell
   pip install -r requirements.txt
   ```
3. Run the application (creates `emp.db` and seeds `admin` automatically):
   ```powershell
   python app.py
   ```
4. Open `http://127.0.0.1:5000` in your browser.

## Admin Credentials
- **Username:** `admin`
- **Password:** `Admin@1233`
