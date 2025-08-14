# Recipe 9: API Versioning 🔄

> Evolve your APIs gracefully without breaking existing clients

## What You'll Learn

By the end of this recipe, you'll know how to:

- ✅ Implement URL-based API versioning properly
- ✅ Structure your code to support multiple API versions
- ✅ Handle breaking vs non-breaking changes
- ✅ Migrate clients between API versions safely
- ✅ Deprecate old API versions responsibly
- ✅ Test multiple API versions efficiently
- ✅ Document version differences clearly

## The Problem

Most developers handle API changes poorly, leading to broken integrations:

```python
# ❌ BAD: Breaking changes without versioning
class TaskSerializer(serializers.ModelSerializer):
    # Changed field name - breaks all clients!
    task_name = serializers.CharField(source='title')  # Was 'title' before
    
    # Removed field - breaks clients expecting it!
    # description = serializers.CharField()  # Clients still expect this
    
    # Changed field type - breaks validation!
    priority = serializers.IntegerField()  # Was CharField before
```

**The result?** Angry clients, broken integrations, and emergency hotfixes.

## The Solution: URL-Based Versioning

Use clear, explicit version numbers in URLs: `/api/v1/tasks/`, `/api/v2/tasks/`

**Why URL versioning?**
- ✅ **Clear and explicit** - version is obvious in every request
- ✅ **Cache-friendly** - different URLs cache separately
- ✅ **Easy to test** - can test multiple versions simultaneously
- ✅ **Client-friendly** - no special headers required
- ✅ **Tooling support** - works with all HTTP tools

## Step 1: Project Structure for Versioning

Organise your code to support multiple versions cleanly:

```
apps/
  tasks/
    models.py                    # Shared across versions
    services.py                  # Shared business logic
    selectors.py                 # Shared queries
    api/
      __init__.py
      v1/
        __init__.py
        serializers.py           # V1-specific serializers
        views.py                 # V1-specific views
        urls.py                  # V1-specific URLs
        filters.py               # V1-specific filters
        permissions.py           # V1-specific permissions
      v2/
        __init__.py
        serializers.py           # V2-specific serializers
        views.py                 # V2-specific views
        urls.py                  # V2-specific URLs
        filters.py               # V2-specific filters
        permissions.py           # V2-specific permissions
      common/                    # Shared API utilities
        __init__.py
        mixins.py
        pagination.py
        throttling.py
```

## Step 2: URL Configuration

Set up clean URL routing for multiple versions:

```python
# config/urls.py
from django.contrib import admin
from django.urls import path, include

urlpatterns = [
    path('admin/', admin.site.urls),
    # API versioning
    path('api/v1/', include('apps.tasks.api.v1.urls', namespace='v1')),
    path('api/v2/', include('apps.tasks.api.v2.urls', namespace='v2')),
    # Health checks and docs
    path('health/', include('common.health.urls')),
    path('api/docs/', include('common.docs.urls')),
]

# Support for version discovery
urlpatterns += [
    path('api/', include('common.version_discovery.urls')),
]
```

```python
# apps/tasks/api/v1/urls.py
from django.urls import path
from . import views

app_name = 'tasks_v1'

urlpatterns = [
    path('tasks/', views.TaskListCreateView.as_view(), name='task-list-create'),
    path('tasks/<int:pk>/', views.TaskDetailView.as_view(), name='task-detail'),
    path('tasks/<int:pk>/comments/', views.TaskCommentListView.as_view(), name='task-comments'),
]
```

```python
# apps/tasks/api/v2/urls.py
from django.urls import path
from . import views

app_name = 'tasks_v2'

urlpatterns = [
    # V2 has different URL structure
    path('tasks/', views.TaskListCreateView.as_view(), name='task-list-create'),
    path('tasks/<int:pk>/', views.TaskDetailView.as_view(), name='task-detail'),
    path('tasks/<int:pk>/activities/', views.TaskActivityListView.as_view(), name='task-activities'),
    # V2 introduces new endpoints
    path('tasks/bulk/', views.TaskBulkOperationsView.as_view(), name='task-bulk-operations'),
    path('tasks/templates/', views.TaskTemplateListView.as_view(), name='task-templates'),
]
```

## Step 3: Version-Specific Serializers

Create serializers for each API version:

```python
# apps/tasks/api/v1/serializers.py
from rest_framework import serializers
from ...models import Task

class TaskV1Serializer(serializers.ModelSerializer):
    """V1 Task serializer - original format."""
    
    class Meta:
        model = Task
        fields = [
            'id',
            'title',
            'description', 
            'completed',
            'created_at',
            'updated_at',
            'created_by_username',  # V1 format
        ]
        read_only_fields = ['id', 'created_at', 'updated_at']
    
    created_by_username = serializers.CharField(
        source='created_by.username', 
        read_only=True
    )

class TaskCreateV1Serializer(serializers.ModelSerializer):
    """V1 Task creation serializer."""
    
    class Meta:
        model = Task
        fields = ['title', 'description']
    
    def validate_title(self, value):
        if len(value) > 100:  # V1 had shorter limit
            raise serializers.ValidationError("Title too long")
        return value
```

```python
# apps/tasks/api/v2/serializers.py
from rest_framework import serializers
from ...models import Task

class TaskV2Serializer(serializers.ModelSerializer):
    """V2 Task serializer - enhanced format."""
    
    class Meta:
        model = Task
        fields = [
            'id',
            'title',
            'description',
            'status',           # V2: Changed from 'completed' boolean
            'priority',         # V2: New field
            'due_date',         # V2: New field
            'estimated_hours',  # V2: New field
            'tags',            # V2: New field
            'created_at',
            'updated_at',
            'created_by',      # V2: Full user object instead of username
            'assigned_to',     # V2: New field
        ]
        read_only_fields = ['id', 'created_at', 'updated_at']
    
    status = serializers.ChoiceField(
        choices=['pending', 'in_progress', 'completed', 'cancelled']
    )
    created_by = UserV2Serializer(read_only=True)
    assigned_to = UserV2Serializer(read_only=True, allow_null=True)
    tags = serializers.StringRelatedField(many=True, read_only=True)

class TaskCreateV2Serializer(serializers.ModelSerializer):
    """V2 Task creation serializer with enhanced validation."""
    
    class Meta:
        model = Task
        fields = [
            'title', 'description', 'priority', 'due_date', 
            'estimated_hours', 'assigned_to_id'
        ]
    
    def validate_title(self, value):
        if len(value) > 200:  # V2 allows longer titles
            raise serializers.ValidationError("Title too long")
        return value
    
    def validate_due_date(self, value):
        if value and value < timezone.now():
            raise serializers.ValidationError("Due date cannot be in the past")
        return value

class UserV2Serializer(serializers.ModelSerializer):
    """V2 User representation."""
    
    class Meta:
        model = User
        fields = ['id', 'username', 'first_name', 'last_name', 'email']
```

## Step 4: Version-Specific Views

Create views that handle version-specific behaviour:

```python
# apps/tasks/api/v1/views.py
from rest_framework import generics, permissions
from common.responses import APIResponse
from ...services import create_task, update_task, TaskNotFound
from ...selectors import list_user_tasks
from .serializers import TaskV1Serializer, TaskCreateV1Serializer

class TaskListCreateView(generics.GenericAPIView):
    """V1 Task list and create endpoint."""
    
    permission_classes = [permissions.IsAuthenticated]
    
    def get(self, request):
        """List tasks - V1 format."""
        tasks = list_user_tasks(user_id=request.user.id)
        
        # V1 pagination (simple offset-based)
        page = int(request.GET.get('page', 1))
        per_page = min(int(request.GET.get('per_page', 20)), 50)  # V1 limit
        
        start = (page - 1) * per_page
        end = start + per_page
        page_tasks = tasks[start:end]
        
        serializer = TaskV1Serializer(page_tasks, many=True)
        
        return APIResponse.success(
            data=serializer.data,
            extra_meta={
                'version': 'v1',
                'pagination': {
                    'page': page,
                    'per_page': per_page,
                    'total': len(tasks)
                }
            },
            request_id=request.id
        )
    
    def post(self, request):
        """Create task - V1 format."""
        serializer = TaskCreateV1Serializer(data=request.data)
        
        if not serializer.is_valid():
            return APIResponse.error(
                code='validation_failed',
                message='Invalid data provided',
                details=serializer.errors,
                request_id=request.id
            )
        
        try:
            # V1 creates tasks with default priority 'medium'
            task = create_task(
                user_id=request.user.id,
                priority='medium',  # V1 default
                **serializer.validated_data
            )
        except Exception as e:
            return APIResponse.error(
                code='task_creation_failed',
                message=str(e),
                request_id=request.id
            )
        
        return APIResponse.success(
            data=TaskV1Serializer(task).data,
            extra_meta={'version': 'v1'},
            status_code=201,
            request_id=request.id
        )
```

```python
# apps/tasks/api/v2/views.py
from rest_framework import generics, permissions, status
from rest_framework.decorators import action
from rest_framework.response import Response
from drf_spectacular.utils import extend_schema

from common.responses import APIResponse
from ...services import create_task, update_task, bulk_update_tasks
from ...selectors import list_user_tasks_v2, get_task_activities
from .serializers import TaskV2Serializer, TaskCreateV2Serializer

class TaskListCreateView(generics.GenericAPIView):
    """V2 Task list and create endpoint with enhanced features."""
    
    permission_classes = [permissions.IsAuthenticated]
    
    @extend_schema(
        summary='List tasks (V2)',
        description='Enhanced task listing with filtering and cursor pagination',
        parameters=[
            # V2 has more filter options
            OpenApiParameter('status', str, enum=['pending', 'in_progress', 'completed']),
            OpenApiParameter('priority', str, enum=['low', 'medium', 'high']),
            OpenApiParameter('assigned_to', int, description='Filter by assignee'),
            OpenApiParameter('cursor', str, description='Cursor for pagination'),
        ],
    )
    def get(self, request):
        """List tasks - V2 format with enhanced filtering."""
        # V2 supports advanced filtering
        filters = {
            'status': request.GET.get('status'),
            'priority': request.GET.get('priority'),
            'assigned_to': request.GET.get('assigned_to'),
        }
        
        # V2 uses cursor pagination
        cursor = request.GET.get('cursor')
        per_page = min(int(request.GET.get('per_page', 20)), 100)  # V2 higher limit
        
        result = list_user_tasks_v2(
            user_id=request.user.id,
            filters=filters,
            cursor=cursor,
            per_page=per_page
        )
        
        serializer = TaskV2Serializer(result['tasks'], many=True)
        
        return APIResponse.success(
            data=serializer.data,
            extra_meta={
                'version': 'v2',
                'pagination': {
                    'cursor': result.get('next_cursor'),
                    'has_next': result.get('has_next', False),
                    'per_page': per_page
                }
            },
            request_id=request.id
        )
    
    def post(self, request):
        """Create task - V2 format with enhanced features."""
        serializer = TaskCreateV2Serializer(data=request.data)
        
        if not serializer.is_valid():
            return APIResponse.error(
                code='validation_failed',
                message='Invalid data provided',
                details=serializer.errors,
                status_code=status.HTTP_400_BAD_REQUEST,
                request_id=request.id
            )
        
        try:
            task = create_task(
                user_id=request.user.id,
                **serializer.validated_data
            )
        except Exception as e:
            return APIResponse.error(
                code='task_creation_failed',
                message=str(e),
                status_code=status.HTTP_400_BAD_REQUEST,
                request_id=request.id
            )
        
        return APIResponse.success(
            data=TaskV2Serializer(task).data,
            extra_meta={'version': 'v2'},
            status_code=status.HTTP_201_CREATED,
            request_id=request.id
        )
    
    @action(detail=False, methods=['patch'])
    def bulk_update(self, request):
        """V2-only bulk update endpoint."""
        task_ids = request.data.get('task_ids', [])
        updates = request.data.get('updates', {})
        
        if not task_ids:
            return APIResponse.error(
                code='missing_task_ids',
                message='task_ids is required',
                status_code=status.HTTP_400_BAD_REQUEST,
                request_id=request.id
            )
        
        try:
            updated_count = bulk_update_tasks(
                task_ids=task_ids,
                user_id=request.user.id,
                updates=updates
            )
        except Exception as e:
            return APIResponse.error(
                code='bulk_update_failed',
                message=str(e),
                status_code=status.HTTP_400_BAD_REQUEST,
                request_id=request.id
            )
        
        return APIResponse.success(
            data={'updated_count': updated_count},
            extra_meta={'version': 'v2'},
            request_id=request.id
        )
```

## Step 5: Version Discovery and Documentation

Help clients discover and understand different API versions:

```python
# common/version_discovery/views.py
from rest_framework.decorators import api_view, permission_classes
from rest_framework.permissions import AllowAny
from rest_framework.response import Response
from django.urls import reverse

@api_view(['GET'])
@permission_classes([AllowAny])
def api_versions(request):
    """Discover available API versions."""
    versions = {
        'versions': [
            {
                'version': 'v1',
                'status': 'deprecated',
                'deprecated_date': '2024-01-15T00:00:00Z',
                'sunset_date': '2024-07-15T00:00:00Z',
                'documentation_url': request.build_absolute_uri('/api/docs/v1/'),
                'endpoints': {
                    'tasks': request.build_absolute_uri('/api/v1/tasks/'),
                }
            },
            {
                'version': 'v2',
                'status': 'current',
                'documentation_url': request.build_absolute_uri('/api/docs/v2/'),
                'endpoints': {
                    'tasks': request.build_absolute_uri('/api/v2/tasks/'),
                    'bulk_operations': request.build_absolute_uri('/api/v2/tasks/bulk/'),
                }
            }
        ],
        'current_version': 'v2',
        'deprecated_versions': ['v1']
    }
    
    return Response(versions)

# common/version_discovery/urls.py
from django.urls import path
from . import views

urlpatterns = [
    path('', views.api_versions, name='api-versions'),
]
```

## Step 6: Version-Aware Services

Keep business logic version-agnostic when possible:

```python
# apps/tasks/services.py (version-agnostic)
from django.db import transaction
from .models import Task

@transaction.atomic
def create_task(*, user_id: int, title: str, description: str = '', **kwargs):
    """
    Create a task. Version-agnostic service.
    Additional fields in kwargs are handled gracefully.
    """
    # Extract known fields, ignore unknown ones
    priority = kwargs.get('priority', 'medium')
    due_date = kwargs.get('due_date')
    estimated_hours = kwargs.get('estimated_hours')
    assigned_to_id = kwargs.get('assigned_to_id')
    
    task = Task.objects.create(
        created_by_id=user_id,
        title=title,
        description=description,
        priority=priority,
        due_date=due_date,
        estimated_hours=estimated_hours,
        assigned_to_id=assigned_to_id
    )
    
    return task

# For version-specific behaviour, use separate functions
def create_task_v1_compatible(*, user_id: int, title: str, description: str = ''):
    """Create task with V1 defaults and behaviour."""
    return create_task(
        user_id=user_id,
        title=title,
        description=description,
        priority='medium',  # V1 default
        # V1 doesn't support other fields
    )

def create_task_v2_enhanced(*, user_id: int, title: str, **kwargs):
    """Create task with V2 features."""
    return create_task(
        user_id=user_id,
        title=title,
        **kwargs  # V2 supports all fields
    )
```

## Step 7: Migration Between Versions

Help clients migrate from old to new versions:

```python
# common/migration/views.py
from rest_framework.decorators import api_view, permission_classes
from rest_framework.permissions import IsAuthenticated
from rest_framework.response import Response

@api_view(['POST'])
@permission_classes([IsAuthenticated])
def migrate_v1_to_v2(request):
    """
    Migration helper: convert V1 request format to V2.
    This helps clients understand the differences.
    """
    v1_data = request.data
    
    # Convert V1 format to V2 format
    v2_data = {
        'title': v1_data.get('title'),
        'description': v1_data.get('description', ''),
        'priority': 'medium',  # V1 default
        # V2 has these new optional fields:
        'due_date': None,
        'estimated_hours': None,
        'assigned_to_id': None,
    }
    
    # Explain the differences
    migration_notes = {
        'changes': [
            'V2 uses status instead of completed boolean',
            'V2 supports priority field (low/medium/high)',
            'V2 supports due_date for task scheduling',
            'V2 supports estimated_hours for planning',
            'V2 supports assigned_to_id for task assignment',
            'V2 returns full user objects instead of just usernames'
        ],
        'breaking_changes': [
            'completed field removed - use status="completed" instead',
            'created_by_username removed - use created_by.username instead',
        ],
        'new_features': [
            'Bulk operations endpoint: /api/v2/tasks/bulk/',
            'Advanced filtering: status, priority, assigned_to',
            'Cursor-based pagination for better performance',
        ]
    }
    
    return Response({
        'v1_data': v1_data,
        'v2_equivalent': v2_data,
        'migration_notes': migration_notes
    })
```

## Step 8: Testing Multiple Versions

Test all versions to ensure they work correctly:

```python
# tests/test_api_versions.py
import pytest
from rest_framework.test import APIClient
from django.urls import reverse
from tests.factories import UserFactory, TaskFactory

@pytest.mark.django_db
class TestAPIVersioning:
    
    def test_v1_task_list_format(self):
        """Test V1 returns expected format."""
        user = UserFactory()
        task = TaskFactory(created_by=user, title='Test Task')
        
        client = APIClient()
        client.force_authenticate(user=user)
        
        response = client.get('/api/v1/tasks/')
        
        assert response.status_code == 200
        data = response.json()
        
        # V1 format checks
        assert data['success'] is True
        assert data['meta']['version'] == 'v1'
        
        task_data = data['data'][0]
        assert 'created_by_username' in task_data  # V1 format
        assert 'status' not in task_data  # V2 field
        assert 'priority' not in task_data  # V2 field
    
    def test_v2_task_list_format(self):
        """Test V2 returns expected format."""
        user = UserFactory()
        task = TaskFactory(created_by=user, title='Test Task')
        
        client = APIClient()
        client.force_authenticate(user=user)
        
        response = client.get('/api/v2/tasks/')
        
        assert response.status_code == 200
        data = response.json()
        
        # V2 format checks
        assert data['success'] is True
        assert data['meta']['version'] == 'v2'
        
        task_data = data['data'][0]
        assert 'created_by' in task_data  # V2 format (full object)
        assert 'status' in task_data  # V2 field
        assert 'priority' in task_data  # V2 field
        assert 'created_by_username' not in task_data  # V1 field removed
    
    def test_v2_bulk_operations(self):
        """Test V2-only bulk operations."""
        user = UserFactory()
        tasks = TaskFactory.create_batch(3, created_by=user)
        
        client = APIClient()
        client.force_authenticate(user=user)
        
        # V2 bulk endpoint should exist
        response = client.patch('/api/v2/tasks/bulk/', {
            'task_ids': [t.id for t in tasks],
            'updates': {'status': 'completed'}
        }, format='json')
        
        assert response.status_code == 200
        
        # V1 bulk endpoint should not exist
        response = client.patch('/api/v1/tasks/bulk/', {}, format='json')
        assert response.status_code == 404
    
    @pytest.mark.parametrize('version,expected_fields', [
        ('v1', ['id', 'title', 'description', 'completed', 'created_by_username']),
        ('v2', ['id', 'title', 'description', 'status', 'priority', 'created_by']),
    ])
    def test_version_specific_fields(self, version, expected_fields):
        """Test that each version returns correct fields."""
        user = UserFactory()
        task = TaskFactory(created_by=user)
        
        client = APIClient()
        client.force_authenticate(user=user)
        
        response = client.get(f'/api/{version}/tasks/')
        data = response.json()
        
        task_data = data['data'][0]
        for field in expected_fields:
            assert field in task_data, f"Field {field} missing in {version}"
```

## Step 9: Deprecation Strategy

Plan how to deprecate old versions responsibly:

```python
# common/deprecation/middleware.py
from django.http import HttpResponse
from django.utils.deprecation import MiddlewareMixin
from django.utils import timezone
import re

class DeprecationMiddleware(MiddlewareMixin):
    """Add deprecation headers to old API versions."""
    
    DEPRECATION_CONFIG = {
        'v1': {
            'deprecated_date': '2024-01-15T00:00:00Z',
            'sunset_date': '2024-07-15T00:00:00Z',
            'message': 'API v1 is deprecated. Please migrate to v2.',
            'migration_guide': 'https://docs.myapi.com/migration/v1-to-v2'
        }
    }
    
    def process_response(self, request, response):
        # Extract version from URL
        version_match = re.match(r'/api/(v\d+)/', request.path)
        if not version_match:
            return response
        
        version = version_match.group(1)
        deprecation_info = self.DEPRECATION_CONFIG.get(version)
        
        if deprecation_info:
            response['Deprecation'] = 'true'
            response['Sunset'] = deprecation_info['sunset_date']
            response['Link'] = f'<{deprecation_info["migration_guide"]}>; rel="deprecation"'
            response['X-Deprecation-Message'] = deprecation_info['message']
            
            # Log deprecation usage for monitoring
            import logging
            logger = logging.getLogger('api.deprecation')
            logger.warning(f'Deprecated API {version} used', extra={
                'version': version,
                'path': request.path,
                'user_agent': request.META.get('HTTP_USER_AGENT'),
                'ip': request.META.get('REMOTE_ADDR'),
            })
        
        return response
```

## Step 10: Documentation per Version

Document each version separately:

```python
# For drf-spectacular, create version-specific schemas
from drf_spectacular.views import SpectacularAPIView, SpectacularRedocView

# config/urls.py (add these)
urlpatterns += [
    # V1 Documentation
    path('api/schema/v1/', SpectacularAPIView.as_view(
        api_version='v1',
        urlconf='apps.tasks.api.v1.urls'
    ), name='schema-v1'),
    path('api/docs/v1/', SpectacularRedocView.as_view(
        url_name='schema-v1',
        title='My API v1 Documentation (Deprecated)'
    ), name='docs-v1'),
    
    # V2 Documentation  
    path('api/schema/v2/', SpectacularAPIView.as_view(
        api_version='v2',
        urlconf='apps.tasks.api.v2.urls'
    ), name='schema-v2'),
    path('api/docs/v2/', SpectacularRedocView.as_view(
        url_name='schema-v2',
        title='My API v2 Documentation'
    ), name='docs-v2'),
]
```

## Version Comparison Guide

### V1 → V2 Breaking Changes

| Feature | V1 | V2 | Migration |
|---------|----|----|-----------|
| Task status | `completed: boolean` | `status: "pending"\|"in_progress"\|"completed"\|"cancelled"` | Map `completed=true` → `status="completed"` |
| User info | `created_by_username: string` | `created_by: {id, username, name, email}` | Use `created_by.username` |
| Pagination | Offset-based with `page` | Cursor-based with `cursor` | Rewrite pagination logic |
| Priority | Not supported | `priority: "low"\|"medium"\|"high"` | Add priority field |

### V2 New Features

- **Bulk operations**: `POST /api/v2/tasks/bulk/`
- **Task assignment**: `assigned_to_id` field
- **Due dates**: `due_date` field for scheduling
- **Time estimation**: `estimated_hours` field
- **Advanced filtering**: Filter by status, priority, assignee

## Best Practices Checklist

### ✅ Do's

- **Use semantic versioning**: Major.Minor.Patch (v2.1.0)
- **Keep business logic version-agnostic**: Services shouldn't know about versions
- **Add deprecation headers**: Give clients time to migrate
- **Document changes clearly**: Show before/after examples
- **Test all versions**: Ensure backward compatibility
- **Version your documentation**: Separate docs per version

### ❌ Don'ts

- **Don't version everything**: Only version when you have breaking changes
- **Don't support too many versions**: Max 2 active versions
- **Don't break APIs without warning**: Always give migration time
- **Don't duplicate business logic**: Keep services shared
- **Don't forget to communicate**: Announce deprecations early

## Pro Tips 💡

1. **Start with v1**: Don't start with v0 or no version
2. **Plan for deprecation**: Every version will eventually be deprecated
3. **Use feature flags**: Test new versions with subset of users
4. **Monitor version usage**: Track which clients use which versions
5. **Automate testing**: Test all versions in CI/CD
6. **Document migration paths**: Make it easy for clients to upgrade
7. **Provide migration tools**: Help clients convert their code

---

**Next Recipe:** [Error Handling & Monitoring →](10-error-handling-monitoring.md)