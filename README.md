# Django REST API Practice

A Django REST Framework practice project based on a code snippets API. The application lives under [tutorial/](tutorial/), with the API implementation in [tutorial/snippets/](tutorial/snippets/).

## Run locally

Create and activate a Python virtual environment. From the repository root, run:

```bash
cd tutorial
python -m pip install -r requirement.txt
python manage.py migrate
python manage.py runserver
```

Open [localhost:8000](http://127.0.0.1:8000/) and see the URL configuration under [tutorial/tutorial/](tutorial/tutorial/) for the available routes.
