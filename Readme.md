
# Django Auth Project

## Overview
A Django authentication project demonstrating user registration, login, and session management.

## Setup

### Prerequisites
- Python 3.8+
- Django 3.2+
- pip

### Installation
```bash
pip install django
python manage.py migrate
python manage.py runserver
```

## Features
- User registration
- Login/logout functionality
- Password reset
- Session management
- User profile management

## Project Structure
```
auth_project/
├── manage.py
├── auth_project/
│   ├── settings.py
│   ├── urls.py
│   └── wsgi.py
└── accounts/
    ├── models.py
    ├── views.py
    └── urls.py
```

## Usage
1. Navigate to `http://localhost:8000/`
2. Create a new account
3. Log in with credentials
4. Manage your profile

## Contributing
Submit pull requests or issues for improvements.

## License
MIT License
