# Store backend

A starter Django REST Framework API for a store app, with one products endpoint that returns a placeholder response.

## What it does

- Django project `store_backend` with a `products` app.
- `GET /products/` returns `{"message": "Hello World"}` through a Django REST Framework view.
- Django admin at `/admin/`.
- SQLite database for local development.

The `products` app has no models yet, so there is no product data behind the endpoint.

## Built with

- Python
- Django 5.2 (the project was generated with Django 5.1.3)
- Django REST Framework
- SQLite

## How to run it locally

Install the dependencies from `requirements.txt`:

```bash
python -m venv venv
venv\Scripts\activate          # Windows
# source venv/bin/activate     # macOS or Linux
pip install -r requirements.txt
python manage.py migrate
python manage.py runserver
```

Then open `http://127.0.0.1:8000/products/`.

To use the admin, create a user first:

```bash
python manage.py createsuperuser
```

## Settings from the environment

The settings read these environment variables, so nothing secret or machine-specific lives in the code:

| Variable | Default | Use |
| --- | --- | --- |
| `DJANGO_SECRET_KEY` | A local-only placeholder | Any long random string. Set it anywhere other than your own machine. |
| `DJANGO_DEBUG` | `true` | Set to `false` to turn off debug pages outside local development. |
| `DJANGO_ALLOWED_HOSTS` | empty (only localhost works while debug is on) | Comma-separated host names the site answers to, such as `example.com,www.example.com`. Needed when `DJANGO_DEBUG` is `false`. |

## API endpoints

| Method | Path         | Description                                |
| ------ | ------------ | ------------------------------------------ |
| GET    | `/products/` | Returns `{"message": "Hello World"}`       |
| GET    | `/admin/`    | Django admin site                          |

## Project structure

```text
manage.py
requirements.txt   Python dependencies
store_backend/     project settings, root URLs, ASGI and WSGI entry points
products/          products app: views.py, urls.py, models.py, admin.py
```

## Related

The `store` repository holds a React and Vite frontend for the same store. It currently loads its products from the public Fake Store API, not from this backend.
