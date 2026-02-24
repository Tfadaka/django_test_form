# Django Login App

A clean, functional login/register system built with Django and SQLite.

## Features

- ✅ User registration with validation
- ✅ Secure login / logout
- ✅ Protected dashboard (requires login)
- ✅ Flash messages (errors/success)
- ✅ SQLite database (zero config)
- ✅ Beautiful, responsive UI
- ✅ Ready to deploy (Heroku, Railway, Render)

---

## Local Setup

### 1. Install dependencies
```bash
pip install -r requirements.txt
```

### 2. Run migrations
```bash
python manage.py migrate
```

### 3. (Optional) Create a superuser for admin panel
```bash
python manage.py createsuperuser
```

### 4. Start the server
```bash
python manage.py runserver
```

Visit http://127.0.0.1:8000 — you'll be redirected to the login page.

**Admin panel:** http://127.0.0.1:8000/admin

---

## Pages

| URL | Description |
|-----|-------------|
| `/login/` | Login page |
| `/register/` | Registration page |
| `/dashboard/` | Protected dashboard (login required) |
| `/logout/` | Logs out and redirects to login |
| `/admin/` | Django admin panel |

---

## Deploy to Railway (Recommended — Free)

1. Push this folder to a GitHub repo
2. Go to [railway.app](https://railway.app) → New Project → Deploy from GitHub
3. Select your repo — Railway auto-detects Django
4. Add environment variable: `DEBUG=False`
5. Done! Railway provides a public URL

## Deploy to Render (Free tier)

1. Push to GitHub
2. Go to [render.com](https://render.com) → New Web Service
3. Connect your repo
4. Build command: `pip install -r requirements.txt && python manage.py migrate && python manage.py collectstatic --noinput`
5. Start command: `gunicorn django_login.wsgi`
6. Add env var: `DEBUG=False`

## Deploy to Heroku

```bash
# Install Heroku CLI, then:
heroku create your-app-name
git push heroku main
heroku run python manage.py migrate
heroku open
```

---

## Production Checklist

Before going live, update `settings.py`:

```python
# Use environment variable for secret key
import os
SECRET_KEY = os.environ.get('SECRET_KEY', 'fallback-only-for-dev')

# Set to False in production
DEBUG = os.environ.get('DEBUG', 'False') == 'True'

# Set your actual domain
ALLOWED_HOSTS = ['your-domain.com', 'www.your-domain.com']
```

---

## Project Structure

```
django_login/
├── manage.py
├── requirements.txt
├── Procfile              # Heroku/Railway
├── runtime.txt           # Python version
├── django_login/         # Project config
│   ├── settings.py
│   ├── urls.py
│   └── wsgi.py
└── loginapp/             # Main app
    ├── views.py
    ├── urls.py
    └── templates/loginapp/
        ├── base.html
        ├── login.html
        ├── register.html
        └── dashboard.html
```
