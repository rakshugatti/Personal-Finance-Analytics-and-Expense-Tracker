# Personal Finance Analytics and Expense Tracker

A simple web-based Personal Finance Analytics and Expense Tracker built using Flask and SQLite. This application helps users track expenses, categorize spending, and maintain financial records in an easy-to-use interface.

## Features

- Add and manage expenses
- Categorize transactions
- Store expense records in SQLite database
- Simple and lightweight Flask web application
- Track spending history
- User-friendly web interface

## Tech Stack

- Python
- Flask
- Flask-SQLAlchemy
- SQLite
- HTML Templates

## Project Structure

```
Personal-Finance-Analytics-and-Expense-Tracker/
│
├── app.py
├── templates/
├── instance/
├── Scripts/
├── Include/
└── expense-tracker/
```

## Database Schema

### Expense Table

| Field | Type | Description |
|---------|---------|---------|
| id | Integer | Primary Key |
| description | String(200) | Expense description |
| category | String(50) | Expense category |
| amount | Float | Expense amount |
| date | Date | Expense date |

## Installation

### 1. Clone the Repository

```bash
git clone https://github.com/rakshugatti/Personal-Finance-Analytics-and-Expense-Tracker.git
cd Personal-Finance-Analytics-and-Expense-Tracker
```

### 2. Create Virtual Environment

```bash
python -m venv venv
```

### 3. Activate Virtual Environment

#### Windows

```bash
venv\Scripts\activate
```

#### Linux/Mac

```bash
source venv/bin/activate
```

### 4. Install Dependencies

```bash
pip install flask flask-sqlalchemy
```

### 5. Run the Application

```bash
python app.py
```

The application will start at:

```
http://127.0.0.1:5000/
```

## How It Works

1. Users open the application in a browser.
2. Expense data is stored in a local SQLite database.
3. Each expense contains:
   - Description
   - Category
   - Amount
   - Date
4. The application displays expense information through Flask templates.

## Future Enhancements

- Expense CRUD operations
- Monthly spending reports
- Charts and analytics dashboard
- Budget tracking
- User authentication
- Export to CSV/Excel
- Income tracking
- Financial insights and recommendations

## License

This project is open source and available under the MIT License.

## Author

**Rakshith Ugatti**

GitHub: https://github.com/rakshugatti
