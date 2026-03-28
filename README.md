# Spendly - Personal Expense Tracker

A Flask-based web application for tracking personal expenses and understanding spending patterns.

> **Note:** This is an educational project scaffold designed for learning full-stack web development with Flask.

## Overview

Spendly helps users log expenses, categorize spending, and visualize their financial habits. The application provides a clean, modern interface for managing personal finances one transaction at a time.

## Features

### Implemented
- Landing page with hero section and feature showcase
- Responsive navigation with branded UI
- Modern, clean design with Google Fonts (DM Serif Display + DM Sans)
- Expense visualization mockups

### To Be Implemented (Student Exercises)
- User registration and authentication
- Login/logout functionality with session management
- Profile page
- Add, edit, and delete expenses
- Database operations (CRUD)
- Expense categorization
- Spending analytics and summaries

## Tech Stack

| Component | Technology |
|-----------|------------|
| Backend | Flask 3.1.3 |
| WSGI | Werkzeug 3.1.6 |
| Database | SQLite |
| Testing | pytest 8.3.5, pytest-flask 1.3.0 |
| Frontend | HTML5, CSS3, JavaScript |
| Fonts | Google Fonts (DM Serif Display, DM Sans) |

## Project Structure

```
expense-tracker/
├── app.py                  # Flask application and route definitions
├── database/
│   └── db.py               # Database utilities (get_db, init_db, seed_db)
├── templates/
│   ├── base.html           # Base template with navbar and footer
│   ├── landing.html        # Landing/home page
│   ├── login.html          # User login page
│   ├── register.html       # User registration page
│   └── ...                 # Additional templates
├── static/
│   ├── css/
│   │   └── style.css       # Application styles
│   └── js/
│       └── main.js         # Client-side JavaScript
├── requirements.txt        # Python dependencies
├── .gitignore              # Git ignore rules
└── README.md               # This file
```

## Installation

1. **Clone the repository:**
   ```bash
   git clone <repository-url>
   cd expense-tracker
   ```

2. **Create a virtual environment:**
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```

3. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

4. **Run the application:**
   ```bash
   python app.py
   ```

5. **Access the app:**
   Open your browser and navigate to `http://localhost:5001`

## Routes

| Route | Method | Description | Status |
|-------|--------|-------------|--------|
| `/` | GET | Landing page | Implemented |
| `/register` | GET | User registration | Implemented (UI only) |
| `/login` | GET | User login | Implemented (UI only) |
| `/logout` | GET | User logout | Placeholder |
| `/profile` | GET | User profile | Placeholder |
| `/expenses/add` | GET/POST | Add new expense | Placeholder |
| `/expenses/<id>/edit` | GET/POST | Edit expense | Placeholder |
| `/expenses/<id>/delete` | POST | Delete expense | Placeholder |

## Database Schema (Planned)

The database module (`database/db.py`) should implement:

- `get_db()` - Returns a SQLite connection with row_factory and foreign keys enabled
- `init_db()` - Creates all tables using CREATE TABLE IF NOT EXISTS
- `seed_db()` - Inserts sample data for development

### Tables to Create

**users**
- id (INTEGER, PRIMARY KEY)
- username (TEXT, UNIQUE, NOT NULL)
- password_hash (TEXT, NOT NULL)
- created_at (TIMESTAMP)

**expenses**
- id (INTEGER, PRIMARY KEY)
- user_id (INTEGER, FOREIGN KEY → users.id)
- amount (REAL, NOT NULL)
- category (TEXT)
- description (TEXT)
- date (DATE)
- created_at (TIMESTAMP)

## Learning Objectives

This project teaches:

1. **Flask Fundamentals** - Routing, templates, request handling
2. **Database Operations** - SQLite connections, CRUD operations
3. **User Authentication** - Password hashing, session management
4. **Form Handling** - Input validation, CSRF protection
5. **Frontend Integration** - CSS styling, JavaScript interactions
6. **Testing** - Writing pytest tests for Flask applications

## Development

### Running Tests
```bash
pytest
```

### Debug Mode
The application runs in debug mode by default (port 5001). Change this in `app.py` if needed.

## License

This project is for educational purposes.

---

**Built with Flask** | Track every rupee. Own your finances.
