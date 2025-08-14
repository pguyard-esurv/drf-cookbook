# Recipe 8: Testing Your APIs 🧪

> Write tests that actually help you build better APIs

## What You'll Learn

By the end of this recipe, you'll know how to:

- ✅ Set up a proper testing environment
- ✅ Write tests for API endpoints
- ✅ Test serializers independently
- ✅ Test services and business logic
- ✅ Use factories for clean test data
- ✅ Mock external dependencies
- ✅ Test authentication and permissions

## The Problem

Many developers either skip testing or write tests that don't actually help:

```python
# ❌ BAD: Testing implementation details
def test_task_view_uses_correct_serializer():
    assert TaskView.serializer_class == TaskSerializer

# ❌ BAD: Testing the framework
def test_task_has_title_field():
    task = Task()
    assert hasattr(task, 'title')

# ❌ BAD: Unclear, hard to understand
def test_stuff():
    # 50 lines of setup
    # No clear indication of what's being tested
    # No clear assertion
    pass
```

## The Solution: Test Behavior, Not Implementation

Write tests that verify **what your API does**, not **how it does it**.

## Step 1: Test Setup and Organization

### Project Structure for Tests

```
tests/
├── __init__.py
├── conftest.py                 # Pytest configuration
├── factories/                 # Test data factories
│   ├── __init__.py
│   ├── user_factory.py
│   ├── task_factory.py
│   └── order_factory.py
├── test_api/                  # API endpoint tests
│   ├── __init__.py
│   ├── test_task_api.py
│   └── test_user_api.py
├── test_services/             # Business logic tests
│   ├── __init__.py
│   ├── test_task_services.py
│   └── test_order_services.py
├── test_serializers/          # Serializer tests
│   ├── __init__.py
│   ├── test_task_serializers.py
│   └── test_user_serializers.py
└── test_utils/                # Utility tests
    ├── __init__.py
    └── test_helpers.py
```

### Pytest Configuration

```python
# tests/conftest.py
import pytest
from rest_framework.test import APIClient
from django.contrib.auth.models import User
from tests.factories import UserFactory

@pytest.fixture
def api_client():
    """Provide an API client for testing."""
    return APIClient()

@pytest.fixture
def user():
    """Create a test user."""
    return UserFactory()

@pytest.fixture
def authenticated_client(api_client, user):
    """Provide an authenticated API client."""
    api_client.force_authenticate(user=user)
    return api_client

@pytest.fixture
def admin_user():
    """Create an admin user."""
    return UserFactory(is_staff=True, is_superuser=True)

@pytest.fixture
def admin_client(api_client, admin_user):
    """Provide an admin API client."""
    api_client.force_authenticate(user=admin_user)
    return api_client

# Database settings for tests
@pytest.fixture(scope='session')
def django_db_setup():
    """Configure test database."""
    from django.conf import settings
    settings.DATABASES['default'] = {
        'ENGINE': 'django.db.backends.sqlite3',
        'NAME': ':memory:'
    }
```

### Test Settings

```python
# config/settings/test.py
from .base import *

# Use in-memory database for speed
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.sqlite3',
        'NAME': ':memory:'
    }
}

# Disable migrations for speed
class DisableMigrations:
    def __contains__(self, item):
        return True
    def __getitem__(self, item):
        return None

MIGRATION_MODULES = DisableMigrations()

# Disable cache
CACHES = {
    'default': {
        'BACKEND': 'django.core.cache.backends.dummy.DummyCache',
    }
}

# Make password hashing faster
PASSWORD_HASHERS = [
    'django.contrib.auth.hashers.MD5PasswordHasher',
]

# Disable logging during tests
LOGGING_CONFIG = None

# Don't use Celery in tests
CELERY_TASK_ALWAYS_EAGER = True
CELERY_TASK_EAGER_PROPAGATES = True

# Disable external API calls
TESTING = True
```

## Step 2: Test Data Factories

Use factories to create clean, reusable test data:

```python
# tests/factories/user_factory.py
import factory
from django.contrib.auth.models import User
from faker import Faker

fake = Faker()

class UserFactory(factory.django.DjangoModelFactory):
    class Meta:
        model = User
        django_get_or_create = ('username',)
    
    username = factory.Sequence(lambda n: f'user{n}')
    email = factory.LazyAttribute(lambda obj: f'{obj.username}@example.com')
    first_name = factory.LazyFunction(fake.first_name)
    last_name = factory.LazyFunction(fake.last_name)
    is_active = True
    is_staff = False
    is_superuser = False
    
    @factory.post_generation
    def password(obj, create, extracted, **kwargs):
        if not create:
            return
        password = extracted or 'defaultpass123'
        obj.set_password(password)
        obj.save()

# tests/factories/task_factory.py
import factory
from django.utils import timezone
from apps.tasks.models import Task
from .user_factory import UserFactory

class TaskFactory(factory.django.DjangoModelFactory):
    class Meta:
        model = Task
    
    title = factory.Faker('sentence', nb_words=4)
    description = factory.Faker('text', max_nb_chars=200)
    created_by = factory.SubFactory(UserFactory)
    priority = factory.Faker('random_element', elements=['low', 'medium', 'high'])
    completed = False
    created_at = factory.LazyFunction(timezone.now)
    updated_at = factory.LazyFunction(timezone.now)
    
    @factory.lazy_attribute
    def due_date(self):
        """Sometimes add a due date."""
        if factory.Faker('boolean', chance_of_getting_true=30).generate():
            return timezone.now() + timezone.timedelta(
                days=factory.Faker('random_int', min=1, max=30).generate()
            )
        return None

# Custom traits for different scenarios
class TaskFactory(TaskFactory):
    
    class Meta:
        model = Task
    
    @factory.trait
    def completed(self):
        completed = True
        completed_at = factory.LazyFunction(timezone.now)
    
    @factory.trait
    def overdue(self):
        due_date = timezone.now() - timezone.timedelta(days=1)
        completed = False
    
    @factory.trait
    def high_priority(self):
        priority = 'high'
    
    @factory.trait
    def with_tags(self):
        # This would add tags after creation
        pass

# Usage examples:
# TaskFactory()                          # Basic task
# TaskFactory.completed()                # Completed task  
# TaskFactory.overdue()                  # Overdue task
# TaskFactory.create_batch(5)            # 5 tasks
# TaskFactory.build()                    # Don't save to DB
```

## Step 3: Testing API Endpoints

Test your API endpoints from the client's perspective:

```python
# tests/test_api/test_task_api.py
import pytest
from rest_framework import status
from django.urls import reverse
from apps.tasks.models import Task
from tests.factories import UserFactory, TaskFactory

@pytest.mark.django_db
class TestTaskListCreateAPI:
    """Test the task list and create endpoints."""
    
    def test_list_tasks_unauthenticated(self, api_client):
        """Test that unauthenticated requests are rejected."""
        url = reverse('task-list-create')
        response = api_client.get(url)
        
        assert response.status_code == status.HTTP_401_UNAUTHORIZED
    
    def test_list_tasks_authenticated(self, authenticated_client, user):
        """Test that authenticated users can list their tasks."""
        # Create some tasks for the user
        TaskFactory.create_batch(3, created_by=user)
        # Create tasks for other users (should not appear)
        TaskFactory.create_batch(2)
        
        url = reverse('task-list-create')
        response = authenticated_client.get(url)
        
        assert response.status_code == status.HTTP_200_OK
        data = response.json()
        
        # Check response format
        assert 'success' in data
        assert 'data' in data
        assert 'meta' in data
        assert data['success'] is True
        
        # Check data content
        tasks = data['data']
        assert len(tasks) == 3
        
        # Check task structure
        task = tasks[0]
        expected_fields = ['id', 'title', 'description', 'completed', 'created_by', 'created_at']
        for field in expected_fields:
            assert field in task
    
    def test_list_tasks_pagination(self, authenticated_client, user):
        """Test that pagination works correctly."""
        # Create more tasks than the page size
        TaskFactory.create_batch(25, created_by=user)
        
        url = reverse('task-list-create')
        response = authenticated_client.get(url, {'page': 1, 'per_page': 10})
        
        assert response.status_code == status.HTTP_200_OK
        data = response.json()
        
        # Check pagination metadata
        assert 'pagination' in data['meta']
        pagination = data['meta']['pagination']
        assert pagination['page'] == 1
        assert pagination['per_page'] == 10
        assert pagination['total_count'] == 25
        assert pagination['has_next'] is True
        assert pagination['has_previous'] is False
        
        # Check data length
        assert len(data['data']) == 10
    
    def test_create_task_success(self, authenticated_client, user):
        """Test successful task creation."""
        url = reverse('task-list-create')
        task_data = {
            'title': 'New Task',
            'description': 'Task description',
            'priority': 'high'
        }
        
        response = authenticated_client.post(url, task_data, format='json')
        
        assert response.status_code == status.HTTP_201_CREATED
        data = response.json()
        
        # Check response format
        assert data['success'] is True
        assert 'message' in data
        
        # Check created task data
        task_data_response = data['data']
        assert task_data_response['title'] == 'New Task'
        assert task_data_response['description'] == 'Task description'
        assert task_data_response['priority'] == 'high'
        assert task_data_response['completed'] is False
        
        # Verify task was actually created in database
        task = Task.objects.get(id=task_data_response['id'])
        assert task.title == 'New Task'
        assert task.created_by == user
    
    def test_create_task_validation_error(self, authenticated_client):
        """Test that validation errors are handled properly."""
        url = reverse('task-list-create')
        invalid_data = {
            'title': '',  # Empty title should fail
            'priority': 'invalid_priority'  # Invalid priority
        }
        
        response = authenticated_client.post(url, invalid_data, format='json')
        
        assert response.status_code == status.HTTP_400_BAD_REQUEST
        data = response.json()
        
        # Check error format
        assert data['success'] is False
        assert 'error' in data
        assert data['error']['code'] == 'validation_failed'
        assert 'details' in data['error']
        
        # Check specific field errors
        details = data['error']['details']
        assert 'title' in details
        assert 'priority' in details
    
    def test_create_task_business_rule_violation(self, authenticated_client, user):
        """Test business rule violations are handled."""
        # Create maximum number of tasks
        TaskFactory.create_batch(100, created_by=user, completed=False)
        
        url = reverse('task-list-create')
        task_data = {'title': 'One too many'}
        
        response = authenticated_client.post(url, task_data, format='json')
        
        assert response.status_code == status.HTTP_400_BAD_REQUEST
        data = response.json()
        
        assert data['success'] is False
        assert data['error']['code'] == 'business_rule_violation'
        assert 'maximum' in data['error']['message'].lower()

@pytest.mark.django_db
class TestTaskDetailAPI:
    """Test the task detail endpoints."""
    
    def test_get_task_success(self, authenticated_client, user):
        """Test retrieving a specific task."""
        task = TaskFactory(created_by=user, title='My Task')
        
        url = reverse('task-detail', kwargs={'pk': task.id})
        response = authenticated_client.get(url)
        
        assert response.status_code == status.HTTP_200_OK
        data = response.json()
        
        assert data['success'] is True
        assert data['data']['id'] == task.id
        assert data['data']['title'] == 'My Task'
    
    def test_get_task_not_found(self, authenticated_client):
        """Test retrieving non-existent task."""
        url = reverse('task-detail', kwargs={'pk': 99999})
        response = authenticated_client.get(url)
        
        assert response.status_code == status.HTTP_404_NOT_FOUND
        data = response.json()
        
        assert data['success'] is False
        assert data['error']['code'] == 'task_not_found'
    
    def test_get_task_permission_denied(self, authenticated_client):
        """Test that users can't access other users' tasks."""
        other_user = UserFactory()
        task = TaskFactory(created_by=other_user)
        
        url = reverse('task-detail', kwargs={'pk': task.id})
        response = authenticated_client.get(url)
        
        assert response.status_code == status.HTTP_404_NOT_FOUND
    
    def test_update_task_success(self, authenticated_client, user):
        """Test updating a task."""
        task = TaskFactory(created_by=user, title='Old Title', completed=False)
        
        url = reverse('task-detail', kwargs={'pk': task.id})
        update_data = {
            'title': 'New Title',
            'completed': True
        }
        
        response = authenticated_client.put(url, update_data, format='json')
        
        assert response.status_code == status.HTTP_200_OK
        data = response.json()
        
        assert data['success'] is True
        assert data['data']['title'] == 'New Title'
        assert data['data']['completed'] is True
        
        # Verify database was updated
        task.refresh_from_db()
        assert task.title == 'New Title'
        assert task.completed is True
    
    def test_delete_task_success(self, authenticated_client, user):
        """Test deleting a task."""
        task = TaskFactory(created_by=user)
        
        url = reverse('task-detail', kwargs={'pk': task.id})
        response = authenticated_client.delete(url)
        
        assert response.status_code == status.HTTP_204_NO_CONTENT
        data = response.json()
        
        assert data['success'] is True
        assert 'deleted successfully' in data['message']
        
        # Verify task was soft deleted
        task.refresh_from_db()
        assert task.deleted_at is not None

@pytest.mark.django_db 
class TestTaskAPIPermissions:
    """Test various permission scenarios."""
    
    def test_admin_can_access_all_tasks(self, admin_client, user):
        """Test that admin users can access any task."""
        task = TaskFactory(created_by=user)
        
        url = reverse('task-detail', kwargs={'pk': task.id})
        response = admin_client.get(url)
        
        assert response.status_code == status.HTTP_200_OK
    
    def test_rate_limiting(self, authenticated_client):
        """Test that rate limiting works."""
        url = reverse('task-list-create')
        
        # This would depend on your rate limiting implementation
        # Make many requests quickly
        for i in range(100):
            response = authenticated_client.get(url)
            if response.status_code == status.HTTP_429_TOO_MANY_REQUESTS:
                break
        else:
            pytest.skip("Rate limiting not configured or limit too high")
        
        # Check rate limit response format
        data = response.json()
        assert data['success'] is False
        assert data['error']['code'] == 'rate_limit_exceeded'
```

## Step 4: Testing Services

Test your business logic independently:

```python
# tests/test_services/test_task_services.py
import pytest
from unittest.mock import patch, Mock
from django.utils import timezone
from django.db import transaction

from apps.tasks.services import (
    create_task, update_task, delete_task, TaskNotFound
)
from apps.tasks.models import Task, TaskHistory
from tests.factories import UserFactory, TaskFactory

@pytest.mark.django_db
class TestCreateTaskService:
    """Test the create_task service function."""
    
    def test_create_task_basic(self):
        """Test basic task creation."""
        user = UserFactory()
        
        task = create_task(
            user_id=user.id,
            title="Test Task",
            description="Test Description"
        )
        
        # Check task properties
        assert task.title == "Test Task"
        assert task.description == "Test Description"
        assert task.created_by == user
        assert task.priority == "medium"  # default
        assert not task.completed
        assert task.created_at is not None
        
        # Check task was saved
        assert task.id is not None
        assert Task.objects.filter(id=task.id).exists()
    
    def test_create_task_with_all_fields(self):
        """Test task creation with all optional fields."""
        user = UserFactory()
        due_date = timezone.now() + timezone.timedelta(days=7)
        
        task = create_task(
            user_id=user.id,
            title="Complex Task",
            description="Detailed description",
            due_date=due_date,
            priority="high"
        )
        
        assert task.title == "Complex Task"
        assert task.description == "Detailed description"
        assert task.due_date == due_date
        assert task.priority == "high"
    
    def test_create_task_creates_history(self):
        """Test that task creation creates a history record."""
        user = UserFactory()
        
        task = create_task(user_id=user.id, title="History Test")
        
        # Check history was created
        history = TaskHistory.objects.get(task=task)
        assert history.action == "created"
        assert history.changed_by == user
        assert "priority" in history.details
    
    @patch('apps.tasks.services.send_task_notification.delay')
    def test_create_task_with_due_date_sends_notification(self, mock_notify):
        """Test that tasks with due dates trigger notifications."""
        user = UserFactory()
        due_date = timezone.now() + timezone.timedelta(days=7)
        
        task = create_task(
            user_id=user.id,
            title="Due Task",
            due_date=due_date
        )
        
        mock_notify.assert_called_once_with(
            task_id=task.id,
            notification_type="due_date_set"
        )
    
    @patch('apps.tasks.services.send_task_notification.delay')
    def test_create_task_without_due_date_no_notification(self, mock_notify):
        """Test that tasks without due dates don't trigger notifications."""
        user = UserFactory()
        
        create_task(user_id=user.id, title="No Due Date")
        
        mock_notify.assert_not_called()
    
    def test_create_task_enforces_limit(self):
        """Test that the 100 task limit is enforced."""
        user = UserFactory()
        
        # Create 100 active tasks
        TaskFactory.create_batch(100, created_by=user, completed=False)
        
        with pytest.raises(ValueError, match="cannot have more than 100"):
            create_task(user_id=user.id, title="Too many")
    
    def test_create_task_completed_tasks_dont_count_toward_limit(self):
        """Test that completed tasks don't count toward the limit."""
        user = UserFactory()
        
        # Create 100 completed tasks (shouldn't count)
        TaskFactory.create_batch(100, created_by=user, completed=True)
        
        # Should still be able to create new tasks
        task = create_task(user_id=user.id, title="Still allowed")
        assert task.id is not None
    
    def test_create_task_transaction_rollback_on_error(self):
        """Test that transactions roll back properly on errors."""
        user = UserFactory()
        
        with patch('apps.tasks.models.TaskHistory.objects.create') as mock_history:
            mock_history.side_effect = Exception("Database error")
            
            with pytest.raises(Exception):
                create_task(user_id=user.id, title="Should fail")
            
            # Task should not exist due to rollback
            assert not Task.objects.filter(title="Should fail").exists()

@pytest.mark.django_db
class TestUpdateTaskService:
    """Test the update_task service function."""
    
    def test_update_task_success(self):
        """Test successful task update."""
        user = UserFactory()
        task = TaskFactory(created_by=user, title="Old Title")
        
        updated_task = update_task(
            task_id=task.id,
            user_id=user.id,
            title="New Title",
            completed=True
        )
        
        assert updated_task.title == "New Title"
        assert updated_task.completed is True
        assert updated_task.updated_at > task.updated_at
    
    def test_update_task_not_found(self):
        """Test updating non-existent task."""
        user = UserFactory()
        
        with pytest.raises(TaskNotFound):
            update_task(task_id=99999, user_id=user.id, title="New Title")
    
    def test_update_task_wrong_user(self):
        """Test that users can't update other users' tasks."""
        user1 = UserFactory()
        user2 = UserFactory()
        task = TaskFactory(created_by=user1)
        
        with pytest.raises(TaskNotFound):
            update_task(task_id=task.id, user_id=user2.id, title="Hacked")
    
    def test_update_task_no_changes(self):
        """Test updating task with same values."""
        user = UserFactory()
        task = TaskFactory(created_by=user, title="Same Title")
        original_updated_at = task.updated_at
        
        updated_task = update_task(
            task_id=task.id,
            user_id=user.id,
            title="Same Title"  # No actual change
        )
        
        # Should not update timestamp or create history
        assert updated_task.updated_at == original_updated_at
        assert TaskHistory.objects.filter(
            task=task, 
            action="updated"
        ).count() == 0
    
    @patch('apps.tasks.services.send_task_notification.delay')
    def test_update_task_completion_sends_notification(self, mock_notify):
        """Test that completing a task sends notification."""
        user = UserFactory()
        task = TaskFactory(created_by=user, completed=False)
        
        update_task(
            task_id=task.id,
            user_id=user.id,
            completed=True
        )
        
        mock_notify.assert_called_once_with(
            task_id=task.id,
            notification_type="task_completed"
        )
    
    def test_update_task_creates_history(self):
        """Test that updates create history records."""
        user = UserFactory()
        task = TaskFactory(created_by=user, title="Old", priority="low")
        
        update_task(
            task_id=task.id,
            user_id=user.id,
            title="New",
            priority="high"
        )
        
        history = TaskHistory.objects.get(task=task, action="updated")
        assert history.changed_by == user
        
        # Check change details
        changes = history.details
        assert changes['title']['old'] == "Old"
        assert changes['title']['new'] == "New"
        assert changes['priority']['old'] == "low"
        assert changes['priority']['new'] == "high"
```

## Step 5: Testing Serializers

Test your data validation logic:

```python
# tests/test_serializers/test_task_serializers.py
import pytest
from django.utils import timezone
from datetime import timedelta

from apps.tasks.api.v1.serializers import (
    TaskCreateSerializer, TaskUpdateSerializer, TaskSerializer
)
from tests.factories import UserFactory, TaskFactory

class TestTaskCreateSerializer:
    """Test the TaskCreateSerializer."""
    
    def test_valid_data(self):
        """Test serializer with valid data."""
        data = {
            'title': 'New Task',
            'description': 'Task description',
            'priority': 'high',
            'due_date': '2024-12-31T23:59:59Z'
        }
        
        serializer = TaskCreateSerializer(data=data)
        assert serializer.is_valid()
        
        validated = serializer.validated_data
        assert validated['title'] == 'New Task'
        assert validated['priority'] == 'high'
    
    def test_missing_required_field(self):
        """Test validation with missing required field."""
        data = {
            'description': 'Missing title',
        }
        
        serializer = TaskCreateSerializer(data=data)
        assert not serializer.is_valid()
        assert 'title' in serializer.errors
    
    def test_invalid_priority(self):
        """Test validation with invalid priority."""
        data = {
            'title': 'Test Task',
            'priority': 'invalid'
        }
        
        serializer = TaskCreateSerializer(data=data)
        assert not serializer.is_valid()
        assert 'priority' in serializer.errors
    
    def test_title_too_long(self):
        """Test validation with title too long."""
        data = {
            'title': 'x' * 201,  # Max is 200
        }
        
        serializer = TaskCreateSerializer(data=data)
        assert not serializer.is_valid()
        assert 'title' in serializer.errors
        assert 'ensure this field has no more than' in str(serializer.errors['title']).lower()
    
    def test_empty_title_after_strip(self):
        """Test that empty title after stripping whitespace fails."""
        data = {
            'title': '   ',  # Just whitespace
        }
        
        serializer = TaskCreateSerializer(data=data)
        assert not serializer.is_valid()
        assert 'title' in serializer.errors
    
    @pytest.mark.django_db
    def test_duplicate_title_validation(self):
        """Test validation against duplicate titles for same user."""
        user = UserFactory()
        TaskFactory(created_by=user, title='Existing Task')
        
        data = {
            'title': 'Existing Task',
        }
        
        # Create mock request
        class MockRequest:
            user = user
        
        serializer = TaskCreateSerializer(
            data=data,
            context={'request': MockRequest()}
        )
        
        assert not serializer.is_valid()
        assert 'title' in serializer.errors
        assert 'already have a task' in str(serializer.errors['title']).lower()
    
    def test_due_date_in_past(self):
        """Test that due dates in the past are allowed (business rule)."""
        past_date = timezone.now() - timedelta(days=1)
        data = {
            'title': 'Past Due Task',
            'due_date': past_date.isoformat()
        }
        
        serializer = TaskCreateSerializer(data=data)
        # This should be valid - business rules are in services
        assert serializer.is_valid()

class TestTaskSerializer:
    """Test the TaskSerializer for output."""
    
    @pytest.mark.django_db
    def test_serialization_output(self):
        """Test that serialization produces correct output."""
        user = UserFactory(username='testuser')
        task = TaskFactory(
            created_by=user,
            title='Test Task',
            description='Test Description',
            completed=False,
            priority='high'
        )
        
        serializer = TaskSerializer(task)
        data = serializer.data
        
        # Check all expected fields are present
        expected_fields = [
            'id', 'title', 'description', 'completed', 'priority',
            'created_by', 'created_at', 'updated_at', 'is_overdue',
            'days_until_due'
        ]
        for field in expected_fields:
            assert field in data, f"Field {field} missing from serializer output"
        
        # Check field values
        assert data['title'] == 'Test Task'
        assert data['description'] == 'Test Description'
        assert data['completed'] is False
        assert data['priority'] == 'high'
        assert data['created_by'] == 'testuser'
    
    @pytest.mark.django_db
    def test_overdue_calculation(self):
        """Test overdue calculation logic."""
        user = UserFactory()
        
        # Test overdue task
        overdue_task = TaskFactory(
            created_by=user,
            due_date=timezone.now() - timedelta(days=1),
            completed=False
        )
        
        serializer = TaskSerializer(overdue_task)
        assert serializer.data['is_overdue'] is True
        
        # Test completed overdue task (not considered overdue)
        completed_task = TaskFactory(
            created_by=user,
            due_date=timezone.now() - timedelta(days=1),
            completed=True
        )
        
        serializer = TaskSerializer(completed_task)
        assert serializer.data['is_overdue'] is False
        
        # Test task without due date
        no_due_date_task = TaskFactory(created_by=user, due_date=None)
        serializer = TaskSerializer(no_due_date_task)
        assert serializer.data['is_overdue'] is False
    
    @pytest.mark.django_db
    def test_days_until_due_calculation(self):
        """Test days until due calculation."""
        user = UserFactory()
        
        # Task due in 5 days
        future_task = TaskFactory(
            created_by=user,
            due_date=timezone.now() + timedelta(days=5)
        )
        
        serializer = TaskSerializer(future_task)
        assert serializer.data['days_until_due'] == 5
        
        # Task with no due date
        no_due_task = TaskFactory(created_by=user, due_date=None)
        serializer = TaskSerializer(no_due_task)
        assert serializer.data['days_until_due'] is None
```

## Step 6: Mocking External Dependencies

Test in isolation by mocking external services:

```python
# tests/test_services/test_order_services.py
import pytest
from unittest.mock import patch, Mock
from decimal import Decimal
import requests

from apps.orders.services import (
    process_order, PaymentFailed, InsufficientStock
)
from tests.factories import UserFactory, ProductFactory

@pytest.mark.django_db
class TestProcessOrderService:
    """Test the complex order processing service."""
    
    @patch('apps.orders.services.requests.post')
    @patch('apps.notifications.tasks.send_order_confirmation.delay')
    def test_process_order_success(self, mock_email, mock_payment_api):
        """Test successful order processing with mocked payment."""
        # Setup
        user = UserFactory()
        product1 = ProductFactory(price=Decimal('10.00'), stock=5)
        product2 = ProductFactory(price=Decimal('15.00'), stock=3)
        
        # Mock successful payment response
        mock_payment_api.return_value = Mock(
            status_code=200,
            json=Mock(return_value={
                'id': 'pay_123',
                'status': 'succeeded'
            })
        )
        
        items = [
            {'product_id': product1.id, 'quantity': 2},
            {'product_id': product2.id, 'quantity': 1}
        ]
        
        order = process_order(
            user_id=user.id,
            items=items,
            payment_method_id='pm_123',
            shipping_address={'street': '123 Main St', 'city': 'Anytown'}
        )
        
        # Verify order was created correctly
        assert order.user == user
        assert order.total_amount == Decimal('35.00')  # 2*10 + 1*15
        assert order.payment_id == 'pay_123'
        assert order.status == 'processing'
        
        # Verify inventory was decremented
        product1.refresh_from_db()
        product2.refresh_from_db()
        assert product1.stock == 3  # 5 - 2
        assert product2.stock == 2  # 3 - 1
        
        # Verify order items were created
        assert order.items.count() == 2
        
        # Verify external calls were made
        mock_payment_api.assert_called_once()
        mock_email.assert_called_once_with(order.id)
    
    def test_process_order_insufficient_stock(self):
        """Test order processing with insufficient stock."""
        user = UserFactory()
        product = ProductFactory(stock=1)  # Only 1 in stock
        
        items = [
            {'product_id': product.id, 'quantity': 2}  # Trying to order 2
        ]
        
        with pytest.raises(InsufficientStock, match="Only 1 units available"):
            process_order(
                user_id=user.id,
                items=items,
                payment_method_id='pm_123',
                shipping_address={}
            )
        
        # Verify no inventory was changed
        product.refresh_from_db()
        assert product.stock == 1
    
    @patch('apps.orders.services.requests.post')
    def test_process_order_payment_failure_rolls_back_inventory(self, mock_payment_api):
        """Test that payment failure rolls back inventory changes."""
        user = UserFactory()
        product = ProductFactory(stock=5)
        
        # Mock payment failure
        mock_payment_api.return_value = Mock(
            status_code=400,
            json=Mock(return_value={
                'error': 'insufficient_funds',
                'message': 'Not enough funds'
            })
        )
        
        items = [{'product_id': product.id, 'quantity': 2}]
        
        with pytest.raises(PaymentFailed, match="Not enough funds"):
            process_order(
                user_id=user.id,
                items=items,
                payment_method_id='pm_123',
                shipping_address={}
            )
        
        # Verify inventory was rolled back
        product.refresh_from_db()
        assert product.stock == 5  # Unchanged
    
    @patch('apps.orders.services.requests.post')
    def test_process_order_payment_api_timeout(self, mock_payment_api):
        """Test handling of payment API timeouts."""
        user = UserFactory()
        product = ProductFactory(stock=5)
        
        # Mock timeout
        mock_payment_api.side_effect = requests.RequestException("Timeout")
        
        items = [{'product_id': product.id, 'quantity': 1}]
        
        with pytest.raises(PaymentFailed, match="temporarily unavailable"):
            process_order(
                user_id=user.id,
                items=items,
                payment_method_id='pm_123',
                shipping_address={}
            )
        
        # Verify inventory was rolled back
        product.refresh_from_db()
        assert product.stock == 5
```

## Step 7: Integration Tests

Test how all components work together:

```python
# tests/test_integration/test_task_workflow.py
import pytest
from rest_framework.test import APIClient
from django.urls import reverse
from tests.factories import UserFactory

@pytest.mark.django_db
class TestTaskWorkflow:
    """Test complete task management workflow."""
    
    def test_complete_task_lifecycle(self):
        """Test creating, updating, and deleting a task."""
        # Setup
        user = UserFactory()
        client = APIClient()
        client.force_authenticate(user=user)
        
        # Step 1: Create a task
        create_url = reverse('task-list-create')
        task_data = {
            'title': 'Complete Project',
            'description': 'Finish the DRF project',
            'priority': 'high'
        }
        
        response = client.post(create_url, task_data, format='json')
        assert response.status_code == 201
        
        created_task = response.json()['data']
        task_id = created_task['id']
        
        # Step 2: Retrieve the task
        detail_url = reverse('task-detail', kwargs={'pk': task_id})
        response = client.get(detail_url)
        assert response.status_code == 200
        
        task_data = response.json()['data']
        assert task_data['title'] == 'Complete Project'
        assert task_data['completed'] is False
        
        # Step 3: Update the task
        update_data = {
            'title': 'Complete DRF Project',
            'completed': True
        }
        
        response = client.put(detail_url, update_data, format='json')
        assert response.status_code == 200
        
        updated_task = response.json()['data']
        assert updated_task['title'] == 'Complete DRF Project'
        assert updated_task['completed'] is True
        
        # Step 4: List tasks to verify update
        response = client.get(create_url)
        assert response.status_code == 200
        
        tasks = response.json()['data']
        assert len(tasks) == 1
        assert tasks[0]['completed'] is True
        
        # Step 5: Delete the task
        response = client.delete(detail_url)
        assert response.status_code == 204
        
        # Step 6: Verify task is gone from list
        response = client.get(create_url)
        tasks = response.json()['data']
        assert len(tasks) == 0
    
    def test_user_isolation(self):
        """Test that users can only see their own tasks."""
        # Setup two users
        user1 = UserFactory()
        user2 = UserFactory()
        
        client1 = APIClient()
        client1.force_authenticate(user=user1)
        
        client2 = APIClient()
        client2.force_authenticate(user=user2)
        
        # User 1 creates a task
        create_url = reverse('task-list-create')
        task_data = {'title': 'User 1 Task'}
        
        response = client1.post(create_url, task_data, format='json')
        assert response.status_code == 201
        task_id = response.json()['data']['id']
        
        # User 1 can see their task
        response = client1.get(create_url)
        tasks = response.json()['data']
        assert len(tasks) == 1
        
        # User 2 cannot see User 1's task
        response = client2.get(create_url)
        tasks = response.json()['data']
        assert len(tasks) == 0
        
        # User 2 cannot access User 1's task directly
        detail_url = reverse('task-detail', kwargs={'pk': task_id})
        response = client2.get(detail_url)
        assert response.status_code == 404
```

## Common Testing Patterns

### 1. **Test Structure (Arrange-Act-Assert)**

```python
def test_example():
    # Arrange: Set up test data
    user = UserFactory()
    task = TaskFactory(created_by=user)
    
    # Act: Perform the action
    result = update_task(task.id, user.id, completed=True)
    
    # Assert: Check the results
    assert result.completed is True
```

### 2. **Use Descriptive Test Names**

```python
# ❌ BAD
def test_task():
    pass

# ✅ GOOD
def test_create_task_with_due_date_sends_notification():
    pass
```

### 3. **Test One Thing at a Time**

```python
# ❌ BAD: Testing multiple things
def test_task_operations():
    # Tests creation, update, delete all in one test
    pass

# ✅ GOOD: Separate tests
def test_create_task_success():
    pass

def test_update_task_success():
    pass

def test_delete_task_success():
    pass
```

### 4. **Use Parameterized Tests for Similar Cases**

```python
@pytest.mark.parametrize("priority,expected", [
    ("low", "low"),
    ("medium", "medium"), 
    ("high", "high"),
])
def test_task_priority_validation(priority, expected):
    data = {'title': 'Test', 'priority': priority}
    serializer = TaskCreateSerializer(data=data)
    assert serializer.is_valid()
    assert serializer.validated_data['priority'] == expected
```

## Pro Tips 💡

1. **Test behaviour, not implementation**: Focus on what your API does
2. **Use factories for test data**: Keep tests clean and maintainable
3. **Mock external dependencies**: Test in isolation
4. **Test error cases**: Don't just test the happy path
5. **Keep tests fast**: Use in-memory database and avoid I/O
6. **Test at different levels**: Unit tests for services, integration tests for workflows
7. **Use descriptive names**: Make test failures easy to understand

---

**Next Recipe:** [Authentication & Security →](10-authentication.md)