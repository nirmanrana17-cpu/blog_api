# Blog API

A Django REST Framework blog API with authors, categories and posts. Includes an admin panel, a rich text editor (CKEditor 5) and Swagger docs.

## Setup

```
uv sync
uv run python manage.py migrate
uv run python manage.py createsuperuser
uv run python manage.py runserver
```

## Endpoints

- `/api/posts/` blog posts
- `/api/authors/` authors (admin only)
- `/api/categories/` categories
- `/swagger/` API docs
- `/admin/` admin panel