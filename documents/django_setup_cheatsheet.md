# Django Virtual Environment Cheat Sheet

This guide covers the commands needed to set up a Django project in a Python virtual environment.

## 1) Create a Python 3.12 virtual environment

```bash
cd /Users/sarahhill/Documents/vscode-projects/django_project
python3.12 -m venv .venv
```

## 2) Activate the virtual environment

On macOS/Linux:

```bash
source .venv/bin/activate
```

You should see something like:

```bash
(.venv) yourname@Mac django_project %
```

## 3) Upgrade pip

```bash
python -m pip install --upgrade pip
```

## 4) Install Django

```bash
python -m pip install django
```

## 5) Check Django version

```bash
django-admin --version
```

Or:

```bash
python -m django --version
```

## 6) Create a Django project

If you are in the project root:

```bash
django-admin startproject myproject .
```

## 7) Create an app

```bash
python manage.py startapp hello_world
```

Or another app name:

```bash
python manage.py startapp myapp
```

## 8) Apply migrations

```bash
python manage.py migrate
```

## 9) Run the development server

Use a free port if 8000 is already in use:

```bash
python manage.py runserver 127.0.0.1:8080
```

## 10) Save dependencies to requirements.txt

```bash
python -m pip freeze > requirements.txt
```

## Quick full setup sequence

```bash
cd /Users/sarahhill/Documents/vscode-projects/django_project
python3.12 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install django
django-admin startproject myproject .
python manage.py startapp hello_world
python manage.py migrate
python manage.py runserver 127.0.0.1:8080
```

## If the venv already exists

```bash
cd /Users/sarahhill/Documents/vscode-projects/django_project
source .venv/bin/activate
python manage.py startapp hello_world
```

## Common troubleshooting

### VS Code not seeing the venv
- Open a new terminal
- Activate the venv again
- Use Command Palette > Python: Select Interpreter
- Choose the interpreter from the project’s .venv

### Port 8000 already in use
```bash
python manage.py runserver 127.0.0.1:8080
```

### Explorer not showing a new app folder
- Right-click the Explorer panel and select Refresh Explorer
- Or reload the VS Code window

### Wrong Python version
Check:

```bash
python -V
```

It should show Python 3.12.x
