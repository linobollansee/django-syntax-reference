# Django Syntax Reference (Sorted by Frequency)

| Syntax / Keyword | Description | Freq | Example |
|------------------|-------------|------|----------|
| `pip install django` | Installs the Django framework | VC | `pip install django` |
| `django-admin startproject projectname` | Creates a new Django project | VC | `django-admin startproject mysite` |
| `python manage.py startapp appname` | Creates a new Django app within a project | VC | `python manage.py startapp blog` |
| `python manage.py runserver` | Starts the local development server | VC | `python manage.py runserver` |
| `python manage.py makemigrations` | Detects model changes and creates migration files | VC | `python manage.py makemigrations` |
| `python manage.py migrate` | Applies migrations to the database | VC | `python manage.py migrate` |
| `python manage.py createsuperuser` | Creates an admin user | VC | `python manage.py createsuperuser` |
| `from django.db import models` | Imports Django’s ORM base model class | VC | `from django.db import models` |
| `class ModelName(models.Model):` | Defines a database model | VC | `class Post(models.Model): title = models.CharField(max_length=100)` |
| `from django.shortcuts import render` | Renders templates from views | VC | `return render(request, "home.html", {"data": items})` |
| `from django.urls import path` | Defines URL patterns | VC | `urlpatterns = [path('home/', views.home, name='home')]` |
| `def viewname(request):` | Defines a Django view function | VC | `def home(request): return HttpResponse("Hello")` |
| `urlpatterns = [...]` | URL routing list for views | VC | `urlpatterns = [path('', views.index)]` |
| `INSTALLED_APPS` | Django setting listing all active apps | VC | `INSTALLED_APPS = ['django.contrib.admin', 'myapp']` |
| `TEMPLATES` | Django setting for template engine configuration | VC | `TEMPLATES = [{'BACKEND': 'django.template.backends.django.DjangoTemplates'}]` |
| `DATABASES` | Database configuration in settings | VC | `DATABASES = {'default': {'ENGINE': 'django.db.backends.sqlite3', 'NAME': BASE_DIR / 'db.sqlite3'}}` |
| `from django.contrib import admin` | Imports Django admin module | C | `from django.contrib import admin` |
| `admin.site.register(ModelName)` | Registers a model in the Django admin | C | `admin.site.register(Post)` |
| `reverse('route_name')` | Returns URL path from a route name | C | `reverse('home')` |
| `{% extends 'base.html' %}` | Template inheritance in Django templates | C | `{% extends 'base.html' %}` |
| `{% block content %}{% endblock %}` | Defines a template block for content | C | `{% block content %}Hello{% endblock %}` |
| `{% for item in list %}` | Template for-loop syntax | C | `{% for post in posts %}{{ post.title }}{% endfor %}` |
| `{% if condition %}` | Template conditional rendering | C | `{% if user.is_authenticated %}Hi, {{ user.username }}{% endif %}` |
| `@login_required` | Restricts a view to logged-in users | C | `@login_required\ndef dashboard(request): ...` |
| `from django.http import HttpResponse` | Returns raw HTTP responses | C | `return HttpResponse("OK")` |
| `redirect('route_name')` | Redirects to another URL | C | `return redirect('home')` |
| `forms.Form` / `forms.ModelForm` | Defines user input forms | C | `class ContactForm(forms.Form): name = forms.CharField()` |
| `request.GET` / `request.POST` | Accesses query or form data | C | `name = request.POST['name']` |
| `settings.py` | Main configuration file | C | `DEBUG = True` |
| `urls.py` | Defines URL routing for project or app | C | `from django.urls import path` |
| `views.py` | Defines request-handling logic | C | `def index(request): return render(request, 'index.html')` |
| `models.py` | Defines data schema | C | `class Author(models.Model): name = models.CharField(max_length=100)` |
| `python manage.py shell` | Opens Django’s interactive shell | LC | `python manage.py shell` |
| `QuerySet` | ORM abstraction for model queries | LC | `Post.objects.filter(published=True)` |
| `objects.get(pk=id)` | Retrieves a single record by ID | LC | `user = User.objects.get(pk=1)` |
| `objects.filter(...)` | Retrieves multiple records matching criteria | LC | `posts = Post.objects.filter(author=request.user)` |
| `objects.all()` | Returns all records from a table | LC | `users = User.objects.all()` |
| `select_related()` / `prefetch_related()` | Optimizes ORM queries | LC | `Book.objects.select_related('author')` |
| `static files` | Refers to JS/CSS/media handling | LC | `{% load static %}<img src="{% static 'img/logo.png' %}">` |
| `manage.py collectstatic` | Collects static files for deployment | LC | `python manage.py collectstatic` |
| `signals` | Event system for model actions | LC | `post_save.connect(update_profile, sender=User)` |
| `middleware` | Processes requests/responses globally | LC | `MIDDLEWARE = ['django.middleware.security.SecurityMiddleware', ...]` |
| `apps.py` | App configuration file | LC | `class BlogConfig(AppConfig): name = 'blog'` |
| `wsgi.py` / `asgi.py` | Server entry points | R | Used for deployment on WSGI/ASGI servers |
| `python manage.py test` | Runs Django’s unit tests | R | `python manage.py test` |
| `fixtures` | JSON/YAML data used for preloading DB | R | `python manage.py loaddata initial_data.json` |
| `management commands` | Custom CLI commands for projects | R | `python manage.py mycommand` |
