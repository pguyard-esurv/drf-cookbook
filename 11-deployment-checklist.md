# Recipe 11: Deployment Checklist 🚀

> Ship your DRF API to production with confidence

## What You'll Learn

By the end of this recipe, you'll have:

- ✅ A comprehensive pre-deployment checklist
- ✅ Production-ready Django settings
- ✅ Security configurations that actually protect you
- ✅ Monitoring and logging setup
- ✅ Performance optimisations
- ✅ Database migration strategies

## Pre-Deployment Checklist

Use this checklist before every production deployment:

### 📋 Code Quality
- [ ] All tests pass (`pytest`)
- [ ] Code coverage is above 80%
- [ ] Linting passes (`ruff check` or `flake8`)
- [ ] Type checking passes (if using `mypy`)
- [ ] No debug statements or print() calls
- [ ] No hardcoded secrets or URLs
- [ ] All TODO comments addressed
- [ ] Code has been reviewed

### 🔒 Security
- [ ] `DEBUG = False`
- [ ] `SECRET_KEY` is environment variable
- [ ] `ALLOWED_HOSTS` is properly configured
- [ ] HTTPS enforced (`SECURE_SSL_REDIRECT = True`)
- [ ] Security headers configured
- [ ] CORS settings are restrictive
- [ ] Admin URLs are changed
- [ ] Database credentials are secure
- [ ] API rate limiting is enabled
- [ ] Input validation is comprehensive

### 🗄️ Database
- [ ] Database migrations run successfully
- [ ] Database backups are configured
- [ ] Database indexes are optimised
- [ ] Connection pooling is configured
- [ ] Query performance is acceptable
- [ ] Long-running migrations are planned
- [ ] Rollback plan exists

### 🚀 Infrastructure
- [ ] Environment variables are configured
- [ ] Static files are served efficiently
- [ ] Media files storage is configured
- [ ] CDN is configured (if needed)
- [ ] Load balancing is tested
- [ ] SSL certificates are valid
- [ ] DNS is configured correctly
- [ ] Health checks are implemented

### 📊 Monitoring
- [ ] Error tracking is configured (Sentry)
- [ ] Performance monitoring is enabled
- [ ] Log aggregation is working
- [ ] Uptime monitoring is active
- [ ] Database monitoring is configured
- [ ] Alerts are configured for critical issues

### 📈 Performance
- [ ] API response times are under 200ms for 95% of requests
- [ ] Database query counts are optimised
- [ ] Caching is implemented where appropriate
- [ ] Static assets are compressed
- [ ] Image optimisation is configured
- [ ] Memory usage is within limits

## Production Settings Configuration

### Base Production Settings

```python
# config/settings/production.py
import os
from .base import *
from decouple import config

# SECURITY WARNING: don't run with debug turned on in production!
DEBUG = False

# SECURITY WARNING: keep the secret key used in production secret!
SECRET_KEY = config('SECRET_KEY')

ALLOWED_HOSTS = config('ALLOWED_HOSTS', cast=lambda v: [s.strip() for s in v.split(',')])

# Database
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.postgresql',
        'NAME': config('DB_NAME'),
        'USER': config('DB_USER'),
        'PASSWORD': config('DB_PASSWORD'),
        'HOST': config('DB_HOST', default='localhost'),
        'PORT': config('DB_PORT', default='5432'),
        'OPTIONS': {
            'sslmode': 'require',
        },
        'CONN_MAX_AGE': 60,  # Connection pooling
    }
}

# Cache Configuration
CACHES = {
    'default': {
        'BACKEND': 'django_redis.cache.RedisCache',
        'LOCATION': config('REDIS_URL'),
        'OPTIONS': {
            'CLIENT_CLASS': 'django_redis.client.DefaultClient',
            'CONNECTION_POOL_KWARGS': {
                'max_connections': 20,
            },
        }
    }
}

# Session configuration
SESSION_ENGINE = 'django.contrib.sessions.backends.cache'
SESSION_CACHE_ALIAS = 'default'
SESSION_COOKIE_SECURE = True
SESSION_COOKIE_HTTPONLY = True
SESSION_COOKIE_AGE = 3600  # 1 hour

# CSRF Configuration
CSRF_COOKIE_SECURE = True
CSRF_COOKIE_HTTPONLY = True
CSRF_TRUSTED_ORIGINS = config(
    'CSRF_TRUSTED_ORIGINS',
    cast=lambda v: [s.strip() for s in v.split(',')] if v else []
)

# Security Headers
SECURE_BROWSER_XSS_FILTER = True
SECURE_CONTENT_TYPE_NOSNIFF = True
SECURE_HSTS_INCLUDE_SUBDOMAINS = True
SECURE_HSTS_PRELOAD = True
SECURE_HSTS_SECONDS = 31536000  # 1 year
SECURE_SSL_REDIRECT = True
SECURE_PROXY_SSL_HEADER = ('HTTP_X_FORWARDED_PROTO', 'https')

# CORS Configuration
CORS_ALLOWED_ORIGINS = config(
    'CORS_ALLOWED_ORIGINS',
    cast=lambda v: [s.strip() for s in v.split(',')]
)
CORS_ALLOW_CREDENTIALS = True
CORS_PREFLIGHT_MAX_AGE = 86400  # 24 hours

# Static Files
STATIC_URL = '/static/'
STATIC_ROOT = os.path.join(BASE_DIR, 'staticfiles')
STATICFILES_STORAGE = 'whitenoise.storage.CompressedManifestStaticFilesStorage'

# Media Files
MEDIA_URL = '/media/'
MEDIA_ROOT = os.path.join(BASE_DIR, 'media')

# If using cloud storage (AWS S3, Google Cloud, etc.)
if config('USE_S3', default=False, cast=bool):
    AWS_ACCESS_KEY_ID = config('AWS_ACCESS_KEY_ID')
    AWS_SECRET_ACCESS_KEY = config('AWS_SECRET_ACCESS_KEY')
    AWS_STORAGE_BUCKET_NAME = config('AWS_STORAGE_BUCKET_NAME')
    AWS_S3_REGION_NAME = config('AWS_S3_REGION_NAME')
    AWS_S3_CUSTOM_DOMAIN = f'{AWS_STORAGE_BUCKET_NAME}.s3.amazonaws.com'
    AWS_S3_OBJECT_PARAMETERS = {
        'CacheControl': 'max-age=86400',
    }
    DEFAULT_FILE_STORAGE = 'storages.backends.s3boto3.S3Boto3Storage'
    STATICFILES_STORAGE = 'storages.backends.s3boto3.S3StaticStorage'

# Email Configuration
EMAIL_BACKEND = 'django.core.mail.backends.smtp.EmailBackend'
EMAIL_HOST = config('EMAIL_HOST')
EMAIL_PORT = config('EMAIL_PORT', cast=int)
EMAIL_USE_TLS = config('EMAIL_USE_TLS', cast=bool)
EMAIL_HOST_USER = config('EMAIL_HOST_USER')
EMAIL_HOST_PASSWORD = config('EMAIL_HOST_PASSWORD')
DEFAULT_FROM_EMAIL = config('DEFAULT_FROM_EMAIL')
SERVER_EMAIL = config('SERVER_EMAIL', default=DEFAULT_FROM_EMAIL)

# Celery Configuration (if using background tasks)
CELERY_BROKER_URL = config('CELERY_BROKER_URL')
CELERY_RESULT_BACKEND = config('CELERY_RESULT_BACKEND', default=CELERY_BROKER_URL)
CELERY_TASK_SERIALIZER = 'json'
CELERY_RESULT_SERIALIZER = 'json'
CELERY_ACCEPT_CONTENT = ['json']
CELERY_TIMEZONE = TIME_ZONE
CELERY_TASK_SOFT_TIME_LIMIT = 300  # 5 minutes
CELERY_TASK_TIME_LIMIT = 600  # 10 minutes
```

### Logging Configuration

```python
# config/settings/production.py (continued)

LOGGING = {
    'version': 1,
    'disable_existing_loggers': False,
    'formatters': {
        'verbose': {
            'format': '{levelname} {asctime} {module} {process:d} {thread:d} {message}',
            'style': '{',
        },
        'simple': {
            'format': '{levelname} {message}',
            'style': '{',
        },
        'json': {
            '()': 'pythonjsonlogger.jsonlogger.JsonFormatter',
            'format': '%(asctime)s %(name)s %(levelname)s %(message)s'
        },
    },
    'handlers': {
        'console': {
            'level': 'INFO',
            'class': 'logging.StreamHandler',
            'formatter': 'json',
        },
        'file': {
            'level': 'ERROR',
            'class': 'logging.handlers.RotatingFileHandler',
            'filename': '/var/log/django/error.log',
            'maxBytes': 1024*1024*10,  # 10MB
            'backupCount': 5,
            'formatter': 'json',
        },
        'mail_admins': {
            'level': 'ERROR',
            'class': 'django.utils.log.AdminEmailHandler',
            'include_html': True,
            'formatter': 'verbose',
        },
    },
    'root': {
        'handlers': ['console'],
        'level': 'INFO',
    },
    'loggers': {
        'django': {
            'handlers': ['console', 'file'],
            'level': 'INFO',
            'propagate': False,
        },
        'django.request': {
            'handlers': ['console', 'file', 'mail_admins'],
            'level': 'ERROR',
            'propagate': False,
        },
        'django.security': {
            'handlers': ['console', 'file', 'mail_admins'],
            'level': 'ERROR',
            'propagate': False,
        },
        # Your app loggers
        'apps': {
            'handlers': ['console', 'file'],
            'level': 'INFO',
            'propagate': False,
        },
    },
}
```

### DRF Production Settings

```python
# config/settings/production.py (continued)

# DRF Configuration for Production
REST_FRAMEWORK.update({
    'DEFAULT_RENDERER_CLASSES': [
        'rest_framework.renderers.JSONRenderer',
        # Remove BrowsableAPIRenderer in production
    ],
    'DEFAULT_THROTTLE_CLASSES': [
        'rest_framework.throttling.AnonRateThrottle',
        'rest_framework.throttling.UserRateThrottle'
    ],
    'DEFAULT_THROTTLE_RATES': {
        'anon': '100/hour',
        'user': '1000/hour'
    },
    'DEFAULT_PERMISSION_CLASSES': [
        'rest_framework.permissions.IsAuthenticated',
    ],
    'EXCEPTION_HANDLER': 'common.exceptions.custom_exception_handler',
})

# API Documentation (if you want to keep it accessible)
SPECTACULAR_SETTINGS = {
    'TITLE': 'Your API',
    'DESCRIPTION': 'Your API Description',
    'VERSION': '1.0.0',
    'SERVE_INCLUDE_SCHEMA': False,  # Don't expose schema endpoint
    'SWAGGER_UI_SETTINGS': {
        'persistAuthorization': True,
    },
    'COMPONENT_SPLIT_REQUEST': True,
}
```

## Error Monitoring with Sentry

### Install and Configure Sentry

```bash
pip install sentry-sdk[django]
```

```python
# config/settings/production.py
import sentry_sdk
from sentry_sdk.integrations.django import DjangoIntegration
from sentry_sdk.integrations.celery import CeleryIntegration
from sentry_sdk.integrations.redis import RedisIntegration
from sentry_sdk.integrations.logging import LoggingIntegration

# Sentry Configuration
sentry_logging = LoggingIntegration(
    level=logging.INFO,        # Capture info and above as breadcrumbs
    event_level=logging.ERROR  # Send errors as events
)

sentry_sdk.init(
    dsn=config('SENTRY_DSN'),
    integrations=[
        DjangoIntegration(
            transaction_style='url',
            middleware_spans=True,
            signals_spans=False,
        ),
        CeleryIntegration(
            monitor_beat_tasks=True,
            propagate_traces=True,
        ),
        RedisIntegration(),
        sentry_logging,
    ],
    traces_sample_rate=0.1,  # Adjust based on traffic
    send_default_pii=False,   # Don't send personally identifiable information
    release=config('APP_VERSION', default='unknown'),
    environment=config('ENVIRONMENT', default='production'),
    max_breadcrumbs=50,
    attach_stacktrace=True,
)
```

## Health Checks

Create health check endpoints for monitoring:

```python
# common/health.py
from django.http import JsonResponse
from django.db import connection
from django.core.cache import cache
import redis
import time

def health_check(request):
    """Basic health check endpoint."""
    return JsonResponse({
        'status': 'ok',
        'timestamp': time.time()
    })

def health_check_detailed(request):
    """Detailed health check with dependencies."""
    checks = {
        'database': _check_database(),
        'cache': _check_cache(),
        'celery': _check_celery(),
    }
    
    all_healthy = all(check['status'] == 'ok' for check in checks.values())
    status_code = 200 if all_healthy else 503
    
    return JsonResponse({
        'status': 'ok' if all_healthy else 'error',
        'checks': checks,
        'timestamp': time.time()
    }, status=status_code)

def _check_database():
    """Check database connectivity."""
    try:
        with connection.cursor() as cursor:
            cursor.execute('SELECT 1')
        return {'status': 'ok'}
    except Exception as e:
        return {'status': 'error', 'message': str(e)}

def _check_cache():
    """Check cache connectivity."""
    try:
        test_key = 'health_check_test'
        cache.set(test_key, 'test', 30)
        value = cache.get(test_key)
        cache.delete(test_key)
        
        if value == 'test':
            return {'status': 'ok'}
        else:
            return {'status': 'error', 'message': 'Cache not working'}
    except Exception as e:
        return {'status': 'error', 'message': str(e)}

def _check_celery():
    """Check Celery worker connectivity."""
    try:
        from celery import current_app
        inspect = current_app.control.inspect()
        stats = inspect.stats()
        
        if stats:
            return {'status': 'ok', 'workers': len(stats)}
        else:
            return {'status': 'error', 'message': 'No workers available'}
    except Exception as e:
        return {'status': 'error', 'message': str(e)}

# urls.py
urlpatterns = [
    path('health/', health_check, name='health-check'),
    path('health/detailed/', health_check_detailed, name='health-check-detailed'),
]
```

## Environment Variables Template

Create a `.env.example` file for your team:

```bash
# .env.example - Copy to .env and fill in your values

# Django Configuration
SECRET_KEY=your-super-secret-key-here
DEBUG=False
ALLOWED_HOSTS=yourdomain.com,www.yourdomain.com
ENVIRONMENT=production

# Database
DB_NAME=your_db_name
DB_USER=your_db_user
DB_PASSWORD=your_db_password
DB_HOST=localhost
DB_PORT=5432

# Redis
REDIS_URL=redis://localhost:6379/1

# CORS
CORS_ALLOWED_ORIGINS=https://yourdomain.com,https://www.yourdomain.com
CSRF_TRUSTED_ORIGINS=https://yourdomain.com,https://www.yourdomain.com

# Email
EMAIL_HOST=smtp.gmail.com
EMAIL_PORT=587
EMAIL_USE_TLS=True
EMAIL_HOST_USER=your-email@gmail.com
EMAIL_HOST_PASSWORD=your-app-password
DEFAULT_FROM_EMAIL=noreply@yourdomain.com
SERVER_EMAIL=server@yourdomain.com

# Celery (if using)
CELERY_BROKER_URL=redis://localhost:6379/0
CELERY_RESULT_BACKEND=redis://localhost:6379/0

# AWS S3 (if using)
USE_S3=False
AWS_ACCESS_KEY_ID=your-access-key
AWS_SECRET_ACCESS_KEY=your-secret-key
AWS_STORAGE_BUCKET_NAME=your-bucket
AWS_S3_REGION_NAME=us-east-1

# Monitoring
SENTRY_DSN=https://your-sentry-dsn@sentry.io/project-id
APP_VERSION=1.0.0

# API Keys (add your own)
STRIPE_SECRET_KEY=sk_live_...
SENDGRID_API_KEY=SG...
```

## Database Migration Strategy

### Safe Migration Practices

```python
# Example: Safe migration for adding a new field
from django.db import migrations, models

class Migration(migrations.Migration):
    atomic = False  # For large tables
    
    dependencies = [
        ('your_app', '0001_initial'),
    ]
    
    operations = [
        # Step 1: Add field as nullable
        migrations.AddField(
            model_name='yourmodel',
            name='new_field',
            field=models.CharField(max_length=100, null=True, blank=True),
        ),
        
        # Step 2: Populate field with default values (in a separate migration)
        # migrations.RunPython(populate_new_field),
        
        # Step 3: Make field non-nullable (in another migration)
        # migrations.AlterField(
        #     model_name='yourmodel',
        #     name='new_field', 
        #     field=models.CharField(max_length=100),
        # ),
    ]

def populate_new_field(apps, schema_editor):
    """Populate the new field with data."""
    YourModel = apps.get_model('your_app', 'YourModel')
    batch_size = 1000
    
    queryset = YourModel.objects.filter(new_field__isnull=True)
    total = queryset.count()
    
    for i in range(0, total, batch_size):
        batch = queryset[i:i+batch_size]
        for obj in batch:
            obj.new_field = calculate_new_field_value(obj)
        
        YourModel.objects.bulk_update(batch, ['new_field'], batch_size=batch_size)
```

### Zero-Downtime Migration Checklist

1. **Add new columns as nullable first**
2. **Deploy code that can handle both old and new schemas**
3. **Run data migration to populate new columns**
4. **Deploy code that uses new columns**
5. **Remove old columns in a separate deployment**

## Performance Optimisations

### Database Optimisations

```python
# config/settings/production.py

# Database connection pooling
DATABASES['default']['OPTIONS'].update({
    'MAX_CONNS': 20,
    'OPTIONS': {
        'sslmode': 'require',
        # Connection pooling
        'server_side_binding': True,
    }
})

# Query optimisation
DATABASES['default']['OPTIONS'].update({
    'init_command': "SET sql_mode='STRICT_TRANS_TABLES'",
    'charset': 'utf8mb4',
})
```

### Caching Strategy

```python
# Common caching patterns

# Cache expensive queries
@cache_page(60 * 15)  # 15 minutes
def expensive_view(request):
    pass

# Cache template fragments
{% load cache %}
{% cache 300 sidebar user.pk %}
    <!-- expensive sidebar content -->
{% endcache %}

# Cache at the service level
from django.core.cache import cache

def get_user_stats(user_id):
    cache_key = f'user_stats:{user_id}'
    stats = cache.get(cache_key)
    
    if stats is None:
        stats = calculate_user_stats(user_id)
        cache.set(cache_key, stats, 60 * 30)  # 30 minutes
    
    return stats
```

## Deployment Commands

### Using Docker

```dockerfile
# Dockerfile
FROM python:3.11-slim

# Set environment variables
ENV PYTHONDONTWRITEBYTECODE=1
ENV PYTHONUNBUFFERED=1
ENV DJANGO_SETTINGS_MODULE=config.settings.production

# Set work directory
WORKDIR /app

# Install system dependencies
RUN apt-get update \
    && apt-get install -y --no-install-recommends \
        postgresql-client \
        build-essential \
        libpq-dev \
    && rm -rf /var/lib/apt/lists/*

# Install Python dependencies
COPY requirements/production.txt /app/requirements.txt
RUN pip install --no-cache-dir -r requirements.txt

# Copy project
COPY . /app/

# Collect static files
RUN python manage.py collectstatic --noinput

# Create non-root user
RUN useradd --create-home --shell /bin/bash app \
    && chown -R app:app /app
USER app

# Expose port
EXPOSE 8000

# Health check
HEALTHCHECK --interval=30s --timeout=30s --start-period=5s --retries=3 \
    CMD curl -f http://localhost:8000/health/ || exit 1

# Run application
CMD ["gunicorn", "--bind", "0.0.0.0:8000", "--workers", "3", "config.wsgi:application"]
```

### Using Gunicorn

```bash
# gunicorn_config.py
bind = "0.0.0.0:8000"
workers = 3  # (CPU cores * 2) + 1
worker_class = "gevent"
worker_connections = 1000
max_requests = 1000
max_requests_jitter = 100
timeout = 30
keepalive = 2
preload_app = True
```

### Deployment Script

```bash
#!/bin/bash
# deploy.sh

set -e  # Exit on error

echo "Starting deployment..."

# Pull latest code
git pull origin main

# Activate virtual environment
source venv/bin/activate

# Install/update dependencies
pip install -r requirements/production.txt

# Run database migrations
python manage.py migrate

# Collect static files
python manage.py collectstatic --noinput

# Run tests
python manage.py test

# Restart application
sudo systemctl restart your-app
sudo systemctl restart nginx

# Verify deployment
curl -f http://localhost/health/ || exit 1

echo "Deployment completed successfully!"
```

## Monitoring and Alerts

### Key Metrics to Monitor

1. **Response Times**: 95th percentile should be under 500ms
2. **Error Rate**: Should be under 1%
3. **Database Performance**: Query times, connection count
4. **Memory Usage**: Should stay under 80% of available
5. **Disk Space**: Alert when over 85% full
6. **SSL Certificate**: Alert 30 days before expiry

### Sample Monitoring Configuration

```python
# monitoring/metrics.py
import time
from functools import wraps
from django.db import connection
from django.core.cache import cache
import logging

logger = logging.getLogger('monitoring')

def monitor_performance(func):
    """Decorator to monitor function performance."""
    @wraps(func)
    def wrapper(*args, **kwargs):
        start_time = time.time()
        start_queries = len(connection.queries)
        
        try:
            result = func(*args, **kwargs)
            status = 'success'
            return result
        except Exception as e:
            status = 'error'
            logger.exception(f"Error in {func.__name__}: {e}")
            raise
        finally:
            end_time = time.time()
            duration = end_time - start_time
            query_count = len(connection.queries) - start_queries
            
            logger.info(f"Performance: {func.__name__}", extra={
                'duration': duration,
                'query_count': query_count,
                'status': status
            })
            
            # Send to monitoring service
            send_metric('api.function.duration', duration, tags={
                'function': func.__name__,
                'status': status
            })
            
    return wrapper

def send_metric(name, value, tags=None):
    """Send metric to monitoring service."""
    # Implement your monitoring service integration
    pass
```

## Security Hardening

### Additional Security Headers

```python
# security/middleware.py
class SecurityHeadersMiddleware:
    def __init__(self, get_response):
        self.get_response = get_response

    def __call__(self, request):
        response = self.get_response(request)
        
        # Additional security headers
        response['X-Content-Type-Options'] = 'nosniff'
        response['X-Frame-Options'] = 'DENY'
        response['X-XSS-Protection'] = '1; mode=block'
        response['Referrer-Policy'] = 'strict-origin-when-cross-origin'
        response['Content-Security-Policy'] = (
            "default-src 'self'; "
            "script-src 'self' 'unsafe-inline'; "
            "style-src 'self' 'unsafe-inline';"
        )
        
        return response
```

### Admin Security

```python
# config/urls.py
from django.contrib import admin
from django.urls import path, include
import os

# Change admin URL for security
admin_url = os.environ.get('ADMIN_URL', 'admin/')

urlpatterns = [
    path(admin_url, admin.site.urls),
    # ... your other URLs
]

# Customize admin
admin.site.site_header = 'Your App Administration'
admin.site.site_title = 'Your App Admin'
admin.site.index_title = 'Welcome to Your App Administration'
```

## Final Deployment Verification

Run these commands after deployment:

```bash
# Check application status
curl -f https://yourdomain.com/health/

# Check SSL certificate
openssl s_client -connect yourdomain.com:443 -servername yourdomain.com

# Check security headers
curl -I https://yourdomain.com/

# Check API endpoints
curl -H "Authorization: Bearer your-token" https://yourdomain.com/api/v1/tasks/

# Run load test (optional)
ab -n 1000 -c 10 https://yourdomain.com/api/v1/health/
```

## Pro Tips 💡

1. **Deploy during low-traffic hours**: Minimize user impact
2. **Have a rollback plan**: Always be able to quickly revert
3. **Monitor immediately after deployment**: Watch for errors
4. **Use blue-green deployments**: For zero-downtime deployments
5. **Test in staging first**: Staging should mirror production
6. **Document your process**: Make deployments repeatable
7. **Automate everything**: Reduce human error

---

**Congratulations! 🎉** You now have a complete Django DRF Cookbook with production-ready patterns and practices.