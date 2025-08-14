# Recipe 1: Getting Started 🚀

> Your first taste of Django REST Framework done right

## What You'll Learn

By the end of this recipe, you'll have:
- ✅ A properly structured DRF project
- ✅ Essential settings configured for production
- ✅ Your first working API endpoint
- ✅ A foundation that scales

## Ingredients (Prerequisites)

- Python 3.8+ installed
- Basic Django knowledge (models, views, urls)
- A text editor or IDE

## Step 1: Project Setup

### Create Your Project Structure

```bash
# Create and enter your project directory
mkdir my_api_project
cd my_api_project

# Create virtual environment
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Install packages
pip install django djangorestframework python-decouple
```

### Create the Django Project

```bash
# Start Django project
django-admin startproject config .

# Create your first app
python manage.py startapp api

# Create additional directories
mkdir apps
mkdir apps/users
mkdir common
mkdir requirements
```

**Why this structure?** 
- `config/` contains project-wide settings
- `apps/` keeps your business logic organised
- `common/` holds reusable utilities
- `requirements/` manages dependencies per environment

## Step 2: Essential Settings

### Create Environment-Based Settings

```python
# config/settings/base.py
from pathlib import Path
from decouple import config

BASE_DIR = Path(__file__).resolve().parent.parent.parent

# SECURITY WARNING: keep the secret key used in production secret!
SECRET_KEY = config('SECRET_KEY', default='your-dev-secret-key-here')

DEBUG = config('DEBUG', default=True, cast=bool)

ALLOWED_HOSTS = config('ALLOWED_HOSTS', default='localhost,127.0.0.1', cast=lambda v: [s.strip() for s in v.split(',')])

# Application definition
DJANGO_APPS = [
    'django.contrib.admin',
    'django.contrib.auth',
    'django.contrib.contenttypes',
    'django.contrib.sessions',
    'django.contrib.messages',
    'django.contrib.staticfiles',
]

THIRD_PARTY_APPS = [
    'rest_framework',
]

LOCAL_APPS = [
    'api',
]

INSTALLED_APPS = DJANGO_APPS + THIRD_PARTY_APPS + LOCAL_APPS

MIDDLEWARE = [
    'django.middleware.security.SecurityMiddleware',
    'django.contrib.sessions.middleware.SessionMiddleware',
    'django.middleware.common.CommonMiddleware',
    'django.middleware.csrf.CsrfViewMiddleware',
    'django.contrib.auth.middleware.AuthenticationMiddleware',
    'django.contrib.messages.middleware.MessageMiddleware',
    'django.middleware.clickjacking.XFrameOptionsMiddleware',
]

ROOT_URLCONF = 'config.urls'

TEMPLATES = [
    {
        'BACKEND': 'django.template.backends.django.DjangoTemplates',
        'DIRS': [],
        'APP_DIRS': True,
        'OPTIONS': {
            'context_processors': [
                'django.template.context_processors.debug',
                'django.template.context_processors.request',
                'django.contrib.auth.context_processors.auth',
                'django.contrib.messages.context_processors.messages',
            ],
        },
    },
]

WSGI_APPLICATION = 'config.wsgi.application'

# Database
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.sqlite3',
        'NAME': BASE_DIR / 'db.sqlite3',
    }
}

# Internationalization
LANGUAGE_CODE = 'en-us'
TIME_ZONE = 'UTC'
USE_I18N = True
USE_TZ = True

# Static files (CSS, JavaScript, Images)
STATIC_URL = '/static/'
STATIC_ROOT = BASE_DIR / 'staticfiles'

# Default primary key field type
DEFAULT_AUTO_FIELD = 'django.db.models.BigAutoField'

# REST Framework Configuration
REST_FRAMEWORK = {
    'DEFAULT_AUTHENTICATION_CLASSES': [
        'rest_framework.authentication.SessionAuthentication',
    ],
    'DEFAULT_PERMISSION_CLASSES': [
        'rest_framework.permissions.IsAuthenticated',
    ],
    'DEFAULT_RENDERER_CLASSES': [
        'rest_framework.renderers.JSONRenderer',
    ],
    'DEFAULT_PARSER_CLASSES': [
        'rest_framework.parsers.JSONParser',
    ],
    'DEFAULT_PAGINATION_CLASS': 'rest_framework.pagination.PageNumberPagination',
    'PAGE_SIZE': 20,
}
```

### Create Environment-Specific Settings

```python
# config/settings/local.py
from .base import *

DEBUG = True

# Add browsable API for development
REST_FRAMEWORK['DEFAULT_RENDERER_CLASSES'] = [
    'rest_framework.renderers.JSONRenderer',
    'rest_framework.renderers.BrowsableAPIRenderer',
]

# Less strict authentication for development
REST_FRAMEWORK['DEFAULT_PERMISSION_CLASSES'] = [
    'rest_framework.permissions.AllowAny',
]

# Enable Django Debug Toolbar for development
if DEBUG:
    INSTALLED_APPS += ['debug_toolbar']
    MIDDLEWARE += ['debug_toolbar.middleware.DebugToolbarMiddleware']
    INTERNAL_IPS = ['127.0.0.1']
```

```python
# config/settings/production.py
from .base import *

DEBUG = False

# Security settings for production
SECURE_BROWSER_XSS_FILTER = True
SECURE_CONTENT_TYPE_NOSNIFF = True
SECURE_HSTS_INCLUDE_SUBDOMAINS = True
SECURE_HSTS_PRELOAD = True
SECURE_HSTS_SECONDS = 3600
SECURE_SSL_REDIRECT = True
SESSION_COOKIE_SECURE = True
CSRF_COOKIE_SECURE = True

# Production database configuration
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.postgresql',
        'NAME': config('DB_NAME'),
        'USER': config('DB_USER'),
        'PASSWORD': config('DB_PASSWORD'),
        'HOST': config('DB_HOST', default='localhost'),
        'PORT': config('DB_PORT', default='5432'),
    }
}
```

**Why separate settings files?**
- Development needs debugging tools and relaxed security
- Production needs strict security and optimised performance
- Testing needs isolated database and specific configurations

## Step 3: Update Main Settings

```python
# config/settings/__init__.py
from .local import *
```

```python
# manage.py (update the settings line)
os.environ.setdefault('DJANGO_SETTINGS_MODULE', 'config.settings')
```

## Step 4: Create Your First API

### Create a Simple Model

```python
# api/models.py
from django.db import models
from django.contrib.auth.models import User

class Task(models.Model):
    title = models.CharField(max_length=200)
    description = models.TextField(blank=True)
    completed = models.BooleanField(default=False)
    created_by = models.ForeignKey(User, on_delete=models.CASCADE)
    created_at = models.DateTimeField(auto_now_add=True)
    updated_at = models.DateTimeField(auto_now=True)

    class Meta:
        ordering = ['-created_at']

    def __str__(self):
        return self.title
```

### Create Your First Serializer

```python
# api/serializers.py
from rest_framework import serializers
from .models import Task

class TaskSerializer(serializers.ModelSerializer):
    """
    Serializer for Task model.
    Handles converting Task objects to/from JSON.
    """
    created_by = serializers.StringRelatedField(read_only=True)
    
    class Meta:
        model = Task
        fields = ['id', 'title', 'description', 'completed', 'created_by', 'created_at', 'updated_at']
        read_only_fields = ['id', 'created_by', 'created_at', 'updated_at']
```

**What's happening here?**
- `ModelSerializer` automatically creates fields based on your model
- `created_by` shows the username instead of user ID
- `read_only_fields` prevent clients from setting these values

### Create Your First View

```python
# api/views.py
from rest_framework import generics, permissions
from rest_framework.response import Response
from rest_framework import status
from .models import Task
from .serializers import TaskSerializer

class TaskListCreateView(generics.ListCreateAPIView):
    """
    List all tasks for the current user, or create a new task.
    """
    serializer_class = TaskSerializer
    permission_classes = [permissions.IsAuthenticated]

    def get_queryset(self):
        """Return tasks for the current user only"""
        return Task.objects.filter(created_by=self.request.user)
    
    def perform_create(self, serializer):
        """Set the created_by field to the current user"""
        serializer.save(created_by=self.request.user)

class TaskDetailView(generics.RetrieveUpdateDestroyAPIView):
    """
    Retrieve, update, or delete a task.
    """
    serializer_class = TaskSerializer
    permission_classes = [permissions.IsAuthenticated]

    def get_queryset(self):
        """Return tasks for the current user only"""
        return Task.objects.filter(created_by=self.request.user)
```

**Why use generic views?**
- Less code to write and maintain
- Built-in support for common patterns (list, create, update, delete)
- Consistent behavior across your API

### Set Up URLs

```python
# api/urls.py
from django.urls import path
from .views import TaskListCreateView, TaskDetailView

urlpatterns = [
    path('tasks/', TaskListCreateView.as_view(), name='task-list-create'),
    path('tasks/<int:pk>/', TaskDetailView.as_view(), name='task-detail'),
]
```

```python
# config/urls.py
from django.contrib import admin
from django.urls import path, include

urlpatterns = [
    path('admin/', admin.site.urls),
    path('api/v1/', include('api.urls')),
]
```

## Step 5: Test Your API

### Run Migrations and Start Server

```bash
# Create and apply migrations
python manage.py makemigrations
python manage.py migrate

# Create a superuser for testing
python manage.py createsuperuser

# Start the development server
python manage.py runserver
```

### Test Your Endpoints

Visit `http://127.0.0.1:8000/api/v1/tasks/` in your browser. You'll see the DRF browsable API!

**Create a task (POST):**
```json
{
    "title": "Learn DRF",
    "description": "Follow the DRF cookbook recipes",
    "completed": false
}
```

**Get all tasks (GET):**
```
GET http://127.0.0.1:8000/api/v1/tasks/
```

## Step 6: Environment Configuration

### Create .env File

```bash
# .env (create in project root)
SECRET_KEY=your-super-secret-key-here
DEBUG=True
ALLOWED_HOSTS=localhost,127.0.0.1
```

### Create Requirements Files

```txt
# requirements/base.txt
Django==4.2.7
djangorestframework==3.14.0
python-decouple==3.8
```

```txt
# requirements/local.txt
-r base.txt
django-debug-toolbar==4.2.0
```

```txt
# requirements/production.txt
-r base.txt
psycopg2==2.9.7
gunicorn==21.2.0
```

## 🎉 Congratulations!

You now have:
- ✅ A properly structured DRF project
- ✅ Environment-based configuration
- ✅ A working API with authentication
- ✅ Proper separation of concerns

## Next Steps

1. **[Recipe 2: Project Structure](02-project-structure.md)** - Learn how to organise larger projects
2. **[Recipe 3: API Responses](03-api-responses.md)** - Create consistent response formats

## Common Issues & Solutions

### "CSRF Token Missing"
If you get CSRF errors, make sure you're including the CSRF token or using the correct authentication method.

### "Permission Denied"
Remember that by default, DRF requires authentication. Log in through the browsable API or adjust permissions for testing.

### Import Errors
Double-check your settings module path and make sure all apps are properly added to `INSTALLED_APPS`.

## Pro Tips 💡

1. **Always use environment variables** for sensitive settings
2. **Start with authentication enabled** - it's harder to add later
3. **Use generic views** until you need custom behavior
4. **Test early and often** - use the browsable API for quick testing

---

**Next Recipe:** [Project Structure →](02-project-structure.md)