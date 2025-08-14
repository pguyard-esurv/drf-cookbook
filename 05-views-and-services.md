# Recipe 5: Views and Services ⚡

> Build maintainable APIs with thin views and thick services

## What You'll Learn

By the end of this recipe, you'll know how to:

- ✅ Keep views thin and focused on HTTP concerns
- ✅ Move business logic to service layers
- ✅ Handle transactions properly
- ✅ Create reusable services across your application
- ✅ Test business logic independently of HTTP
- ✅ Handle errors gracefully

## The Problem

Most Django tutorials lead to "fat views" that are hard to test and maintain:

```python
# ❌ BAD: Fat view doing everything
class OrderCreateView(APIView):
    def post(self, request):
        # 20 lines of data validation
        # 30 lines of business logic
        # 15 lines of email sending
        # 10 lines of inventory updates
        # 25 lines of payment processing
        # This is a nightmare to test and maintain!
        pass
```

## The Solution: Thin Views + Thick Services

**Views** handle HTTP concerns only. **Services** contain all business logic.

## Step 1: Understanding the Separation

### Views Should Only Handle:
- HTTP request/response
- Authentication/authorization
- Input validation (via serializers)
- Output formatting (via serializers)
- Error response formatting

### Services Should Handle:
- Business logic
- Database transactions
- External API calls
- Email sending
- File processing
- Complex calculations

## Step 2: Basic Service Pattern

Let's start with a simple service:

```python
# apps/tasks/services.py
from django.db import transaction
from django.utils import timezone
from typing import Optional, Dict, Any, List
from .models import Task, TaskHistory
from .selectors import get_user_task
from apps.notifications.services import send_task_notification

class TaskNotFound(Exception):
    """Raised when a task is not found."""
    pass

class TaskPermissionDenied(Exception):
    """Raised when user doesn't have permission for a task."""
    pass

@transaction.atomic
def create_task(
    *,
    user_id: int,
    title: str,
    description: str = "",
    due_date: Optional[timezone.datetime] = None,
    priority: str = "medium"
) -> Task:
    """
    Create a new task for a user.
    
    Args:
        user_id: ID of the user creating the task
        title: Task title
        description: Task description (optional)
        due_date: When the task is due (optional)
        priority: Task priority (low, medium, high)
    
    Returns:
        Created Task instance
    
    Raises:
        ValidationError: If input data is invalid
    """
    # Business rule: Users can't have more than 100 active tasks
    active_count = Task.objects.filter(
        created_by_id=user_id,
        completed=False
    ).count()
    
    if active_count >= 100:
        raise ValueError("You cannot have more than 100 active tasks")
    
    # Create the task
    task = Task.objects.create(
        created_by_id=user_id,
        title=title,
        description=description,
        due_date=due_date,
        priority=priority
    )
    
    # Create history record
    TaskHistory.objects.create(
        task=task,
        action="created",
        changed_by_id=user_id,
        details={"priority": priority}
    )
    
    # Send notification if due date is set
    if due_date:
        send_task_notification.delay(
            task_id=task.id,
            notification_type="due_date_set"
        )
    
    return task

@transaction.atomic
def update_task(
    *,
    task_id: int,
    user_id: int,
    **updates
) -> Task:
    """
    Update an existing task.
    
    Args:
        task_id: ID of the task to update
        user_id: ID of the user making the update
        **updates: Fields to update
    
    Returns:
        Updated Task instance
    
    Raises:
        TaskNotFound: If task doesn't exist
        TaskPermissionDenied: If user doesn't own the task
    """
    try:
        task = get_user_task(task_id=task_id, user_id=user_id)
    except Task.DoesNotExist:
        raise TaskNotFound(f"Task {task_id} not found")
    
    # Track what changed for history
    changes = {}
    
    # Update fields
    for field, value in updates.items():
        if hasattr(task, field):
            old_value = getattr(task, field)
            if old_value != value:
                setattr(task, field, value)
                changes[field] = {"old": old_value, "new": value}
    
    if changes:
        task.updated_at = timezone.now()
        task.save(update_fields=list(updates.keys()) + ['updated_at'])
        
        # Record history
        TaskHistory.objects.create(
            task=task,
            action="updated",
            changed_by_id=user_id,
            details=changes
        )
        
        # Send notification if task was completed
        if 'completed' in changes and changes['completed']['new']:
            send_task_notification.delay(
                task_id=task.id,
                notification_type="task_completed"
            )
    
    return task

def delete_task(*, task_id: int, user_id: int) -> None:
    """
    Soft delete a task.
    
    Args:
        task_id: ID of the task to delete
        user_id: ID of the user deleting the task
    
    Raises:
        TaskNotFound: If task doesn't exist
        TaskPermissionDenied: If user doesn't own the task
    """
    try:
        task = get_user_task(task_id=task_id, user_id=user_id)
    except Task.DoesNotExist:
        raise TaskNotFound(f"Task {task_id} not found")
    
    # Business rule: Can't delete completed tasks older than 30 days
    if task.completed and task.updated_at < timezone.now() - timezone.timedelta(days=30):
        raise ValueError("Cannot delete completed tasks older than 30 days")
    
    with transaction.atomic():
        # Record deletion in history
        TaskHistory.objects.create(
            task=task,
            action="deleted",
            changed_by_id=user_id,
            details={"title": task.title}
        )
        
        # Soft delete
        task.deleted_at = timezone.now()
        task.save(update_fields=['deleted_at'])

def bulk_update_tasks(
    *,
    task_ids: List[int],
    user_id: int,
    updates: Dict[str, Any]
) -> int:
    """
    Update multiple tasks at once.
    
    Args:
        task_ids: List of task IDs to update
        user_id: ID of the user making the updates
        updates: Fields to update
    
    Returns:
        Number of tasks updated
    
    Raises:
        ValueError: If trying to update too many tasks at once
    """
    if len(task_ids) > 50:
        raise ValueError("Cannot update more than 50 tasks at once")
    
    with transaction.atomic():
        # Get all tasks the user owns
        tasks = Task.objects.filter(
            id__in=task_ids,
            created_by_id=user_id,
            deleted_at__isnull=True
        ).select_for_update()
        
        updated_count = 0
        for task in tasks:
            changes = {}
            for field, value in updates.items():
                if hasattr(task, field):
                    old_value = getattr(task, field)
                    if old_value != value:
                        setattr(task, field, value)
                        changes[field] = {"old": old_value, "new": value}
            
            if changes:
                task.updated_at = timezone.now()
                task.save()
                updated_count += 1
                
                # Record history
                TaskHistory.objects.create(
                    task=task,
                    action="bulk_updated",
                    changed_by_id=user_id,
                    details=changes
                )
        
        return updated_count
```

## Step 3: Thin Views Using Services

Now let's create thin views that use our services:

```python
# apps/tasks/api/v1/views.py
from rest_framework import generics, permissions, status
from rest_framework.response import Response
from rest_framework.decorators import action
from drf_spectacular.utils import extend_schema

from common.responses import APIResponse
from ...services import (
    create_task, update_task, delete_task, bulk_update_tasks,
    TaskNotFound, TaskPermissionDenied
)
from ...selectors import list_user_tasks, get_user_task
from .serializers import (
    TaskCreateSerializer, TaskUpdateSerializer, TaskSerializer,
    TaskBulkUpdateSerializer
)

class TaskListCreateView(generics.GenericAPIView):
    """
    List tasks or create a new task.
    """
    permission_classes = [permissions.IsAuthenticated]
    
    @extend_schema(
        summary="List user tasks",
        responses={200: TaskSerializer(many=True)}
    )
    def get(self, request):
        """List all tasks for the current user."""
        # Use selector for optimised queries
        tasks = list_user_tasks(user_id=request.user.id)
        
        # Apply any filtering/pagination here
        page = self.paginate_queryset(tasks)
        if page is not None:
            serializer = TaskSerializer(page, many=True)
            return self.get_paginated_response(serializer.data)
        
        serializer = TaskSerializer(tasks, many=True)
        return APIResponse.success(
            data=serializer.data,
            request_id=request.id
        )
    
    @extend_schema(
        summary="Create a new task",
        request=TaskCreateSerializer,
        responses={
            201: TaskSerializer,
            400: "Validation error"
        }
    )
    def post(self, request):
        """Create a new task."""
        # Validate input
        serializer = TaskCreateSerializer(data=request.data)
        
        if not serializer.is_valid():
            return APIResponse.error(
                code="validation_failed",
                message="The provided data is invalid",
                details=serializer.errors,
                request_id=request.id
            )
        
        # Call service to handle business logic
        try:
            task = create_task(
                user_id=request.user.id,
                **serializer.validated_data
            )
        except ValueError as e:
            return APIResponse.error(
                code="business_rule_violation",
                message=str(e),
                status_code=status.HTTP_400_BAD_REQUEST,
                request_id=request.id
            )
        except Exception as e:
            # Log unexpected errors
            logger.exception("Unexpected error creating task", extra={
                'user_id': request.user.id,
                'request_id': request.id
            })
            return APIResponse.error(
                code="task_creation_failed",
                message="An error occurred while creating the task",
                status_code=status.HTTP_500_INTERNAL_SERVER_ERROR,
                request_id=request.id
            )
        
        # Return success response
        return APIResponse.success(
            data=TaskSerializer(task).data,
            message="Task created successfully",
            status_code=status.HTTP_201_CREATED,
            request_id=request.id
        )

class TaskDetailView(generics.GenericAPIView):
    """
    Retrieve, update, or delete a specific task.
    """
    permission_classes = [permissions.IsAuthenticated]
    
    def get(self, request, pk):
        """Get a specific task."""
        try:
            task = get_user_task(task_id=pk, user_id=request.user.id)
        except TaskNotFound:
            return APIResponse.error(
                code="task_not_found",
                message="The requested task does not exist",
                status_code=status.HTTP_404_NOT_FOUND,
                request_id=request.id
            )
        
        return APIResponse.success(
            data=TaskSerializer(task).data,
            request_id=request.id
        )
    
    def put(self, request, pk):
        """Update a task."""
        # Validate input
        serializer = TaskUpdateSerializer(data=request.data)
        
        if not serializer.is_valid():
            return APIResponse.error(
                code="validation_failed",
                message="The provided data is invalid",
                details=serializer.errors,
                request_id=request.id
            )
        
        # Call service
        try:
            task = update_task(
                task_id=pk,
                user_id=request.user.id,
                **serializer.validated_data
            )
        except TaskNotFound:
            return APIResponse.error(
                code="task_not_found",
                message="The requested task does not exist",
                status_code=status.HTTP_404_NOT_FOUND,
                request_id=request.id
            )
        except ValueError as e:
            return APIResponse.error(
                code="business_rule_violation",
                message=str(e),
                status_code=status.HTTP_400_BAD_REQUEST,
                request_id=request.id
            )
        
        return APIResponse.success(
            data=TaskSerializer(task).data,
            message="Task updated successfully",
            request_id=request.id
        )
    
    def delete(self, request, pk):
        """Delete a task."""
        try:
            delete_task(task_id=pk, user_id=request.user.id)
        except TaskNotFound:
            return APIResponse.error(
                code="task_not_found",
                message="The requested task does not exist",
                status_code=status.HTTP_404_NOT_FOUND,
                request_id=request.id
            )
        except ValueError as e:
            return APIResponse.error(
                code="business_rule_violation",
                message=str(e),
                status_code=status.HTTP_400_BAD_REQUEST,
                request_id=request.id
            )
        
        return APIResponse.success(
            message="Task deleted successfully",
            status_code=status.HTTP_204_NO_CONTENT,
            request_id=request.id
        )

class TaskBulkOperationsView(generics.GenericAPIView):
    """
    Handle bulk operations on tasks.
    """
    permission_classes = [permissions.IsAuthenticated]
    
    @extend_schema(
        summary="Bulk update tasks",
        request=TaskBulkUpdateSerializer
    )
    def patch(self, request):
        """Update multiple tasks at once."""
        serializer = TaskBulkUpdateSerializer(data=request.data)
        
        if not serializer.is_valid():
            return APIResponse.error(
                code="validation_failed",
                message="The provided data is invalid",
                details=serializer.errors,
                request_id=request.id
            )
        
        try:
            updated_count = bulk_update_tasks(
                task_ids=serializer.validated_data['task_ids'],
                user_id=request.user.id,
                updates=serializer.validated_data['updates']
            )
        except ValueError as e:
            return APIResponse.error(
                code="business_rule_violation",
                message=str(e),
                status_code=status.HTTP_400_BAD_REQUEST,
                request_id=request.id
            )
        
        return APIResponse.success(
            data={"updated_count": updated_count},
            message=f"Successfully updated {updated_count} tasks",
            request_id=request.id
        )
```

## Step 4: Advanced Service Patterns

### Services with External Dependencies

```python
# apps/orders/services.py
from django.db import transaction
from django.conf import settings
from typing import Dict, Any
import requests
import logging

logger = logging.getLogger(__name__)

class PaymentFailed(Exception):
    """Raised when payment processing fails."""
    pass

class InsufficientStock(Exception):
    """Raised when there's not enough inventory."""
    pass

@transaction.atomic
def process_order(
    *,
    user_id: int,
    items: List[Dict[str, Any]],
    payment_method_id: str,
    shipping_address: Dict[str, str]
) -> Order:
    """
    Process a complete order including payment and inventory.
    
    This is a complex business operation that involves:
    1. Inventory checking and reservation
    2. Payment processing
    3. Order creation
    4. Email notifications
    """
    # Step 1: Validate and reserve inventory
    reserved_items = []
    total_amount = 0
    
    try:
        for item in items:
            product_id = item['product_id']
            quantity = item['quantity']
            
            # Check and reserve stock
            product = Product.objects.select_for_update().get(id=product_id)
            if product.stock < quantity:
                raise InsufficientStock(
                    f"Only {product.stock} units available for {product.name}"
                )
            
            # Reserve the stock
            product.stock -= quantity
            product.save(update_fields=['stock'])
            
            reserved_items.append({
                'product': product,
                'quantity': quantity,
                'unit_price': product.price
            })
            total_amount += product.price * quantity
        
        # Step 2: Process payment
        payment_result = _process_payment(
            amount=total_amount,
            payment_method_id=payment_method_id,
            user_id=user_id
        )
        
        # Step 3: Create order
        order = Order.objects.create(
            user_id=user_id,
            total_amount=total_amount,
            payment_id=payment_result['payment_id'],
            status='processing',
            shipping_address=shipping_address
        )
        
        # Step 4: Create order items
        for item_data in reserved_items:
            OrderItem.objects.create(
                order=order,
                product=item_data['product'],
                quantity=item_data['quantity'],
                unit_price=item_data['unit_price']
            )
        
        # Step 5: Send confirmation email
        from apps.notifications.tasks import send_order_confirmation
        send_order_confirmation.delay(order.id)
        
        return order
        
    except PaymentFailed:
        # Rollback inventory reservations
        for item_data in reserved_items:
            product = item_data['product']
            product.stock += item_data['quantity']
            product.save(update_fields=['stock'])
        raise
    
    except Exception:
        # Rollback inventory reservations
        for item_data in reserved_items:
            product = item_data['product']
            product.stock += item_data['quantity']
            product.save(update_fields=['stock'])
        raise

def _process_payment(*, amount: Decimal, payment_method_id: str, user_id: int) -> Dict:
    """
    Process payment with external payment provider.
    
    Returns:
        Dict with payment details
        
    Raises:
        PaymentFailed: If payment processing fails
    """
    try:
        # Call external payment API
        response = requests.post(
            f"{settings.PAYMENT_PROVIDER_URL}/charges",
            json={
                'amount': int(amount * 100),  # Convert to cents
                'payment_method_id': payment_method_id,
                'customer_id': user_id
            },
            headers={
                'Authorization': f"Bearer {settings.PAYMENT_PROVIDER_KEY}",
                'Content-Type': 'application/json'
            },
            timeout=30
        )
        
        if response.status_code == 200:
            payment_data = response.json()
            logger.info(f"Payment processed successfully: {payment_data['id']}")
            return {
                'payment_id': payment_data['id'],
                'status': payment_data['status']
            }
        else:
            error_data = response.json()
            logger.error(f"Payment failed: {error_data}")
            raise PaymentFailed(error_data.get('message', 'Payment processing failed'))
            
    except requests.RequestException as e:
        logger.error(f"Payment API request failed: {e}")
        raise PaymentFailed("Payment service is temporarily unavailable")
```

### Service Composition

```python
# apps/tasks/services.py - Advanced composition
from apps.notifications.services import NotificationService
from apps.analytics.services import AnalyticsService

def complete_task_with_analytics(*, task_id: int, user_id: int) -> Task:
    """
    Complete a task and trigger related services.
    
    This demonstrates service composition - one service
    calling multiple other services.
    """
    with transaction.atomic():
        # Core task completion
        task = update_task(
            task_id=task_id,
            user_id=user_id,
            completed=True,
            completed_at=timezone.now()
        )
        
        # Update user's task completion statistics
        AnalyticsService.record_task_completion(
            user_id=user_id,
            task_id=task_id,
            completion_time=timezone.now(),
            task_priority=task.priority
        )
        
        # Send notifications
        NotificationService.send_task_completion_notification(
            user_id=user_id,
            task_title=task.title
        )
        
        # Check for achievements
        _check_completion_achievements(user_id=user_id)
        
        return task

def _check_completion_achievements(*, user_id: int) -> None:
    """Check if user has earned any achievements."""
    from apps.gamification.services import check_user_achievements
    
    # This could trigger badge awards, streak tracking, etc.
    check_user_achievements(user_id=user_id, event_type='task_completed')
```

## Step 5: Error Handling in Services

Create a robust error handling strategy:

```python
# common/exceptions.py - Custom service exceptions
class ServiceException(Exception):
    """Base exception for service layer errors."""
    def __init__(self, message: str, code: str = None, details: Dict = None):
        self.message = message
        self.code = code or self.__class__.__name__.lower()
        self.details = details or {}
        super().__init__(self.message)

class ValidationError(ServiceException):
    """Raised for business rule validation errors."""
    pass

class NotFoundError(ServiceException):
    """Raised when a resource is not found."""
    pass

class PermissionError(ServiceException):
    """Raised for permission-related errors."""
    pass

class ExternalServiceError(ServiceException):
    """Raised when external service calls fail."""
    pass

# Usage in services
def create_task(*, user_id: int, title: str, **kwargs) -> Task:
    # Validate business rules
    if len(title.strip()) == 0:
        raise ValidationError(
            message="Task title cannot be empty",
            code="empty_title"
        )
    
    # Check permissions
    if not _user_can_create_tasks(user_id):
        raise PermissionError(
            message="User does not have permission to create tasks",
            code="insufficient_permissions"
        )
    
    # Check business constraints
    active_count = Task.objects.filter(
        created_by_id=user_id, 
        completed=False
    ).count()
    
    if active_count >= 100:
        raise ValidationError(
            message="Maximum number of active tasks reached",
            code="max_tasks_exceeded",
            details={"limit": 100, "current": active_count}
        )
    
    return Task.objects.create(
        created_by_id=user_id,
        title=title.strip(),
        **kwargs
    )
```

### Handling Service Errors in Views

```python
# apps/tasks/api/v1/views.py - Error handling
from common.exceptions import (
    ServiceException, ValidationError, NotFoundError, PermissionError
)

class TaskCreateView(generics.GenericAPIView):
    def post(self, request):
        serializer = TaskCreateSerializer(data=request.data)
        
        if not serializer.is_valid():
            return APIResponse.error(
                code="validation_failed",
                message="Input validation failed",
                details=serializer.errors,
                request_id=request.id
            )
        
        try:
            task = create_task(
                user_id=request.user.id,
                **serializer.validated_data
            )
        except ValidationError as e:
            return APIResponse.error(
                code=e.code,
                message=e.message,
                details=e.details,
                status_code=status.HTTP_400_BAD_REQUEST,
                request_id=request.id
            )
        except PermissionError as e:
            return APIResponse.error(
                code=e.code,
                message=e.message,
                status_code=status.HTTP_403_FORBIDDEN,
                request_id=request.id
            )
        except ServiceException as e:
            # Generic service error
            logger.exception("Service error in task creation", extra={
                'user_id': request.user.id,
                'error_code': e.code
            })
            return APIResponse.error(
                code=e.code,
                message=e.message,
                status_code=status.HTTP_500_INTERNAL_SERVER_ERROR,
                request_id=request.id
            )
        
        return APIResponse.success(
            data=TaskSerializer(task).data,
            status_code=status.HTTP_201_CREATED,
            request_id=request.id
        )
```

## Step 6: Testing Services

Services are much easier to test than fat views:

```python
# tests/test_services/test_task_services.py
import pytest
from unittest.mock import patch, Mock
from django.db import transaction
from django.utils import timezone

from apps.tasks.services import (
    create_task, update_task, delete_task, TaskNotFound
)
from apps.tasks.models import Task, TaskHistory
from tests.factories import UserFactory, TaskFactory

class TestCreateTask:
    
    @pytest.mark.django_db
    def test_create_task_success(self):
        """Test successful task creation."""
        user = UserFactory()
        
        task = create_task(
            user_id=user.id,
            title="Test Task",
            description="Test Description",
            priority="high"
        )
        
        assert task.id is not None
        assert task.title == "Test Task"
        assert task.description == "Test Description"
        assert task.priority == "high"
        assert task.created_by == user
        assert not task.completed
        
        # Check history was created
        history = TaskHistory.objects.get(task=task)
        assert history.action == "created"
        assert history.changed_by == user
    
    @pytest.mark.django_db
    def test_create_task_with_due_date_sends_notification(self):
        """Test that tasks with due dates trigger notifications."""
        user = UserFactory()
        due_date = timezone.now() + timezone.timedelta(days=7)
        
        with patch('apps.tasks.services.send_task_notification.delay') as mock_notify:
            task = create_task(
                user_id=user.id,
                title="Due Task",
                due_date=due_date
            )
            
            mock_notify.assert_called_once_with(
                task_id=task.id,
                notification_type="due_date_set"
            )
    
    @pytest.mark.django_db
    def test_create_task_max_limit_exceeded(self):
        """Test that users cannot exceed task limits."""
        user = UserFactory()
        
        # Create 100 active tasks
        TaskFactory.create_batch(100, created_by=user, completed=False)
        
        with pytest.raises(ValueError, match="cannot have more than 100"):
            create_task(user_id=user.id, title="Too many tasks")
    
    @pytest.mark.django_db 
    def test_create_task_transaction_rollback(self):
        """Test that transactions roll back on failure."""
        user = UserFactory()
        
        with patch('apps.tasks.services.TaskHistory.objects.create') as mock_history:
            mock_history.side_effect = Exception("Database error")
            
            with pytest.raises(Exception):
                create_task(user_id=user.id, title="Should fail")
            
            # Task should not have been created due to rollback
            assert Task.objects.filter(title="Should fail").count() == 0

class TestUpdateTask:
    
    @pytest.mark.django_db
    def test_update_task_success(self):
        """Test successful task update."""
        user = UserFactory()
        task = TaskFactory(created_by=user, title="Old Title", completed=False)
        
        updated_task = update_task(
            task_id=task.id,
            user_id=user.id,
            title="New Title",
            completed=True
        )
        
        assert updated_task.title == "New Title"
        assert updated_task.completed is True
        
        # Check history
        history = TaskHistory.objects.filter(task=task, action="updated").first()
        assert history is not None
        assert "title" in history.details
        assert "completed" in history.details
    
    @pytest.mark.django_db
    def test_update_task_not_found(self):
        """Test updating non-existent task."""
        user = UserFactory()
        
        with pytest.raises(TaskNotFound):
            update_task(task_id=999, user_id=user.id, title="New Title")
    
    @pytest.mark.django_db
    def test_update_task_completion_sends_notification(self):
        """Test that task completion triggers notification."""
        user = UserFactory()
        task = TaskFactory(created_by=user, completed=False)
        
        with patch('apps.tasks.services.send_task_notification.delay') as mock_notify:
            update_task(
                task_id=task.id,
                user_id=user.id,
                completed=True
            )
            
            mock_notify.assert_called_once_with(
                task_id=task.id,
                notification_type="task_completed"
            )

class TestDeleteTask:
    
    @pytest.mark.django_db
    def test_delete_task_success(self):
        """Test successful task deletion."""
        user = UserFactory()
        task = TaskFactory(created_by=user)
        
        delete_task(task_id=task.id, user_id=user.id)
        
        # Task should be soft deleted
        task.refresh_from_db()
        assert task.deleted_at is not None
        
        # History should be recorded
        history = TaskHistory.objects.filter(task=task, action="deleted").first()
        assert history is not None
    
    @pytest.mark.django_db
    def test_delete_old_completed_task_fails(self):
        """Test that old completed tasks cannot be deleted."""
        user = UserFactory()
        old_date = timezone.now() - timezone.timedelta(days=31)
        
        task = TaskFactory(
            created_by=user,
            completed=True,
            updated_at=old_date
        )
        
        with pytest.raises(ValueError, match="Cannot delete completed tasks"):
            delete_task(task_id=task.id, user_id=user.id)
```

## Benefits of This Architecture

### 1. **Testability**
- Services can be tested without HTTP layer
- Business logic isolated from framework code
- Easy to mock external dependencies

### 2. **Reusability**
- Services can be used by views, management commands, tasks
- Business logic not tied to HTTP requests
- Consistent behaviour across different entry points

### 3. **Maintainability**
- Clear separation of concerns
- Easy to find and modify business logic
- Reduced coupling between components

### 4. **Performance**
- Transaction boundaries clearly defined
- Database operations optimised in services
- External API calls handled efficiently

## Pro Tips 💡

1. **Keep views thin**: Only HTTP concerns in views
2. **Use type hints**: Makes services easier to understand and test
3. **Handle transactions properly**: Use `@transaction.atomic` for multi-step operations
4. **Create custom exceptions**: Better error handling and debugging
5. **Log service operations**: Include context for debugging
6. **Test services thoroughly**: They contain your business logic
7. **Use dependency injection**: Makes testing easier

---

**Next Recipe:** [Contract-First Development →](06-contract-first-development.md)