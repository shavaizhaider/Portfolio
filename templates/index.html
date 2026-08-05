import os
import sqlite3
import re
from datetime import datetime
from flask import Flask, render_template, request, redirect, url_for, flash, jsonify

app = Flask(__name__)
app.secret_key = os.environ.get('SECRET_KEY', 'dev-secret-key-change-in-production')

# ─────────────────────────────────────────────
# Database helpers
# ─────────────────────────────────────────────
DATABASE = os.path.join(os.path.dirname(__file__), 'database.db')


def get_db():
    """Open a database connection."""
    conn = sqlite3.connect(DATABASE)
    conn.row_factory = sqlite3.Row
    return conn


def init_db():
    """Create tables if they do not exist."""
    conn = get_db()
    conn.execute('''
        CREATE TABLE IF NOT EXISTS messages (
            id         INTEGER PRIMARY KEY AUTOINCREMENT,
            name       TEXT    NOT NULL,
            email      TEXT    NOT NULL,
            message    TEXT    NOT NULL,
            created_at TEXT    NOT NULL
        )
    ''')
    conn.commit()
    conn.close()


# ─────────────────────────────────────────────
# Validation helpers
# ─────────────────────────────────────────────
EMAIL_RE = re.compile(r'^[^\s@]+@[^\s@]+\.[^\s@]+$')


def validate_contact(name: str, email: str, message: str) -> list[str]:
    """Return a list of validation error strings (empty if valid)."""
    errors = []
    if not name or len(name.strip()) < 2:
        errors.append('Name must be at least 2 characters.')
    if len(name.strip()) > 100:
        errors.append('Name must be under 100 characters.')
    if not email or not EMAIL_RE.match(email.strip()):
        errors.append('Please enter a valid email address.')
    if not message or len(message.strip()) < 10:
        errors.append('Message must be at least 10 characters.')
    if len(message.strip()) > 5000:
        errors.append('Message must be under 5000 characters.')
    return errors


# ─────────────────────────────────────────────
# Routes
# ─────────────────────────────────────────────
@app.route('/')
def index():
    return render_template('index.html')


@app.route('/contact', methods=['POST'])
def contact():
    name    = request.form.get('name', '').strip()
    email   = request.form.get('email', '').strip()
    message = request.form.get('message', '').strip()

    errors = validate_contact(name, email, message)

    if errors:
        return jsonify({'success': False, 'errors': errors}), 400

    try:
        conn = get_db()
        conn.execute(
            'INSERT INTO messages (name, email, message, created_at) VALUES (?, ?, ?, ?)',
            (name, email, message, datetime.utcnow().strftime('%Y-%m-%d %H:%M:%S'))
        )
        conn.commit()
        conn.close()
    except Exception:
        return jsonify({'success': False, 'errors': ['Server error. Please try again later.']}), 500

    return jsonify({'success': True, 'message': 'Your message has been sent successfully!'})


@app.route('/messages')
def messages():
    conn = get_db()
    rows = conn.execute(
        'SELECT id, name, email, message, created_at FROM messages ORDER BY id DESC'
    ).fetchall()
    conn.close()
    return render_template('messages.html', messages=rows)


# ─────────────────────────────────────────────
# Entry point
# ─────────────────────────────────────────────
if __name__ == '__main__':
    init_db()
    port = int(os.environ.get('PORT', 5000))
    debug = os.environ.get('FLASK_ENV', 'development') == 'development'
    app.run(host='0.0.0.0', port=port, debug=debug)
