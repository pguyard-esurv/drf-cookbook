# Recipe 3: API Responses 📋

> Create consistent, professional API responses that clients love

## What You'll Learn

By the end of this recipe, you'll know how to:

- ✅ Design consistent response formats across your API
- ✅ Handle success and error responses professionally
- ✅ Implement proper pagination for lists
- ✅ Add metadata that helps debugging and monitoring
- ✅ Create a custom response envelope that scales

## The Problem

Most APIs have inconsistent response formats that confuse developers:

```json
// ❌ Inconsistent responses are confusing
GET /api/tasks/
["task1", "task2"]  // Just an array?

GET /api/users/
{
  "results": [...],
  "next": "...",
  "count": 42
}  // Different format for pagination?

POST /api/tasks/
{
  "id": 1,
  "title": "My task"
}  // No indication of success?

// Error responses
{
  "error": "Invalid data"
}  // What kind of error? How to handle?
```

## The Solution: Response Envelopes

Use a **consistent envelope** for all responses, with clear success/error indicators and helpful metadata.

## Step 1: Design Your Response Format

### Success Response (Single Item)
```json
{
  "success": true,
  "data": {
    "id": 1,
    "title": "Learn DRF",
    "completed": false,
    "created_at": "2024-01-15T10:30:00Z"
  },
  "meta": {
    "request_id": "req_123abc",
    "timestamp": "2024-01-15T10:30:00Z",
    "version": "v1"
  }
}
```

### Success Response (List with Pagination)
```json
{
  "success": true,
  "data": [
    {
      "id": 1,
      "title": "Task 1",
      "completed": false
    },
    {
      "id": 2,
      "title": "Task 2", 
      "completed": true
    }
  ],
  "meta": {
    "request_id": "req_456def",
    "timestamp": "2024-01-15T10:30:00Z",
    "version": "v1",
    "pagination": {
      "page": 1,
      "per_page": 20,
      "total_pages": 3,
      "total_count": 47,
      "has_next": true,
      "has_previous": false,
      "next_url": "/api/v1/tasks/?page=2",
      "previous_url": null
    }
  }
}
```

### Error Response
```json
{
  "success": false,
  "error": {
    "code": "validation_failed",
    "message": "The provided data is invalid",
    "details": {
      "title": ["This field is required"],
      "due_date": ["Date must be in the future"]
    }
  },
  "meta": {
    "request_id": "req_789ghi",
    "timestamp": "2024-01-15T10:30:00Z",
    "version": "v1"
  }
}
```

## Step 2: Create Response Utilities

Let's build reusable utilities for consistent responses:

```python
# common/responses.py
from typing import Any, Dict, Optional, List
from django.http import JsonResponse
from django.utils import timezone
from rest_framework.response import Response
from rest_framework import status
import uuid

class APIResponse:
    """Utility class for creating consistent API responses."""
    
    @staticmethod
    def success(
        data: Any = None, 
        message: Optional[str] = None,
        status_code: int = status.HTTP_200_OK,
        request_id: Optional[str] = None,
        extra_meta: Optional[Dict] = None
    ) -> Response:
        """
        Create a success response.
        
        Args:
            data: The response data
            message: Optional success message
            status_code: HTTP status code (default: 200)
            request_id: Unique request identifier
            extra_meta: Additional metadata to include
        """
        response_data = {
            "success": True,
            "data": data,
            "meta": {
                "request_id": request_id or str(uuid.uuid4()),
                "timestamp": timezone.now().isoformat(),
                "version": "v1"  # Could come from request headers
            }
        }
        
        if message:
            response_data["message"] = message
            
        if extra_meta:
            response_data["meta"].update(extra_meta)
            
        return Response(response_data, status=status_code)
    
    @staticmethod
    def error(
        code: str,
        message: str,
        details: Optional[Dict] = None,
        status_code: int = status.HTTP_400_BAD_REQUEST,
        request_id: Optional[str] = None
    ) -> Response:
        """
        Create an error response.
        
        Args:
            code: Error code (e.g., 'validation_failed')
            message: Human-readable error message
            details: Additional error details
            status_code: HTTP status code (default: 400)
            request_id: Unique request identifier
        """
        response_data = {
            "success": False,
            "error": {
                "code": code,
                "message": message
            },
            "meta": {
                "request_id": request_id or str(uuid.uuid4()),
                "timestamp": timezone.now().isoformat(),
                "version": "v1"
            }
        }
        
        if details:
            response_data["error"]["details"] = details
            
        return Response(response_data, status=status_code)
    
    @staticmethod
    def paginated(
        data: List[Any],
        page: int,
        per_page: int,
        total_count: int,
        request_id: Optional[str] = None,
        base_url: Optional[str] = None
    ) -> Response:
        """
        Create a paginated response.
        
        Args:
            data: List of items for current page
            page: Current page number
            per_page: Items per page
            total_count: Total number of items
            request_id: Unique request identifier
            base_url: Base URL for pagination links
        """
        total_pages = (total_count + per_page - 1) // per_page  # Ceiling division
        has_next = page < total_pages
        has_previous = page > 1
        
        # Build pagination URLs if base_url provided
        next_url = None
        previous_url = None
        if base_url:
            if has_next:
                next_url = f"{base_url}?page={page + 1}&per_page={per_page}"
            if has_previous:
                previous_url = f"{base_url}?page={page - 1}&per_page={per_page}"
        
        pagination_meta = {
            "page": page,
            "per_page": per_page,
            "total_pages": total_pages,
            "total_count": total_count,
            "has_next": has_next,
            "has_previous": has_previous,
            "next_url": next_url,
            "previous_url": previous_url
        }
        
        return APIResponse.success(
            data=data,
            extra_meta={"pagination": pagination_meta},
            request_id=request_id
        )
```

## Step 3: Create Middleware for Request IDs

Add middleware to track requests across your application:

```python
# common/middleware.py
import uuid
from django.utils.deprecation import MiddlewareMixin

class RequestIDMiddleware(MiddlewareMixin):
    """
    Middleware to add a unique request ID to each request.
    The request ID can be provided by the client or generated automatically.
    """
    
    def process_request(self, request):
        # Try to get request ID from header, or generate a new one
        request_id = request.META.get('HTTP_X_REQUEST_ID')
        if not request_id:
            request_id = str(uuid.uuid4())
        
        # Store in request for easy access
        request.id = request_id
        
        # Add to META for logging middleware
        request.META['REQUEST_ID'] = request_id
    
    def process_response(self, request, response):
        # Add request ID to response headers
        if hasattr(request, 'id'):
            response['X-Request-ID'] = request.id
        return response
```

## Step 4: Update Views to Use Response Utilities

Now let's update our views to use consistent responses:

```python
# apps/tasks/api/v1/views.py
from rest_framework import generics, permissions
from rest_framework.exceptions import ValidationError
from django.core.paginator import Paginator
from django.urls import reverse

from common.responses import APIResponse
from ...models import Task
from ...services import create_task, update_task, TaskNotFound
from ...selectors import list_user_tasks, get_user_task
from .serializers import TaskCreateSerializer, TaskSerializer, TaskUpdateSerializer

class TaskListCreateView(generics.GenericAPIView):
    """
    List all tasks for the current user, or create a new task.
    """
    permission_classes = [permissions.IsAuthenticated]
    
    def get(self, request):
        """List tasks with pagination."""
        # Get pagination parameters
        page = int(request.GET.get('page', 1))
        per_page = int(request.GET.get('per_page', 20))
        per_page = min(per_page, 100)  # Max 100 items per page
        
        # Get tasks from selector
        tasks_queryset = list_user_tasks(user_id=request.user.id)
        
        # Paginate
        paginator = Paginator(tasks_queryset, per_page)
        page_obj = paginator.get_page(page)
        
        # Serialize data
        serializer = TaskSerializer(page_obj, many=True)
        
        # Build base URL for pagination
        base_url = request.build_absolute_uri().split('?')[0]
        
        return APIResponse.paginated(
            data=serializer.data,
            page=page,
            per_page=per_page,
            total_count=paginator.count,
            request_id=request.id,
            base_url=base_url
        )
    
    def post(self, request):
        """Create a new task."""
        serializer = TaskCreateSerializer(data=request.data)
        
        if not serializer.is_valid():
            return APIResponse.error(
                code="validation_failed",
                message="The provided data is invalid",
                details=serializer.errors,
                request_id=request.id
            )
        
        try:
            task = create_task(
                user_id=request.user.id,
                **serializer.validated_data
            )
        except Exception as e:
            return APIResponse.error(
                code="task_creation_failed",
                message="Failed to create task",
                details={"error": str(e)},
                request_id=request.id
            )
        
        return APIResponse.success(
            data=TaskSerializer(task).data,
            message="Task created successfully",
            status_code=201,
            request_id=request.id
        )

class TaskDetailView(generics.GenericAPIView):
    """
    Retrieve, update, or delete a specific task.
    """
    permission_classes = [permissions.IsAuthenticated]
    
    def get(self, request, pk):
        """Retrieve a specific task."""
        try:
            task = get_user_task(task_id=pk, user_id=request.user.id)
        except TaskNotFound:
            return APIResponse.error(
                code="task_not_found",
                message="The requested task does not exist",
                status_code=404,
                request_id=request.id
            )
        
        return APIResponse.success(
            data=TaskSerializer(task).data,
            request_id=request.id
        )
    
    def put(self, request, pk):
        """Update a specific task."""
        try:
            task = get_user_task(task_id=pk, user_id=request.user.id)
        except TaskNotFound:
            return APIResponse.error(
                code="task_not_found", 
                message="The requested task does not exist",
                status_code=404,
                request_id=request.id
            )
        
        serializer = TaskUpdateSerializer(data=request.data)
        
        if not serializer.is_valid():
            return APIResponse.error(
                code="validation_failed",
                message="The provided data is invalid", 
                details=serializer.errors,
                request_id=request.id
            )
        
        try:
            updated_task = update_task(
                task_id=pk,
                user_id=request.user.id,
                **serializer.validated_data
            )
        except TaskNotFound:
            return APIResponse.error(
                code="task_not_found",
                message="The requested task does not exist",
                status_code=404,
                request_id=request.id
            )
        
        return APIResponse.success(
            data=TaskSerializer(updated_task).data,
            message="Task updated successfully",
            request_id=request.id
        )
    
    def delete(self, request, pk):
        """Delete a specific task."""
        try:
            task = get_user_task(task_id=pk, user_id=request.user.id)
            task.delete()
        except TaskNotFound:
            return APIResponse.error(
                code="task_not_found",
                message="The requested task does not exist",
                status_code=404,
                request_id=request.id
            )
        
        return APIResponse.success(
            data=None,
            message="Task deleted successfully",
            status_code=204,
            request_id=request.id
        )
```

## Step 5: Create Custom Exception Handler

Handle all exceptions consistently:

```python
# common/exceptions.py
from rest_framework.views import exception_handler
from rest_framework import status
from django.core.exceptions import ValidationError
from django.http import Http404
from .responses import APIResponse
import logging

logger = logging.getLogger(__name__)

def custom_exception_handler(exc, context):
    """
    Custom exception handler that returns consistent error responses.
    """
    # Get the request object
    request = context.get('request')
    request_id = getattr(request, 'id', None) if request else None
    
    # Log the exception
    logger.exception(f"API Exception occurred: {exc}", extra={
        'request_id': request_id,
        'path': request.path if request else None,
        'method': request.method if request else None,
    })
    
    # Handle specific exceptions
    if isinstance(exc, Http404):
        return APIResponse.error(
            code="not_found",
            message="The requested resource was not found",
            status_code=status.HTTP_404_NOT_FOUND,
            request_id=request_id
        )
    
    if isinstance(exc, ValidationError):
        return APIResponse.error(
            code="validation_failed",
            message="Validation failed",
            details={"validation_errors": exc.message_dict if hasattr(exc, 'message_dict') else str(exc)},
            status_code=status.HTTP_400_BAD_REQUEST,
            request_id=request_id
        )
    
    # Try DRF's default handler first
    response = exception_handler(exc, context)
    
    if response is not None:
        # Convert DRF's response to our format
        if response.status_code == status.HTTP_400_BAD_REQUEST:
            code = "validation_failed"
            message = "The provided data is invalid"
        elif response.status_code == status.HTTP_401_UNAUTHORIZED:
            code = "authentication_required"
            message = "Authentication credentials were not provided"
        elif response.status_code == status.HTTP_403_FORBIDDEN:
            code = "permission_denied"
            message = "You do not have permission to perform this action"
        elif response.status_code == status.HTTP_404_NOT_FOUND:
            code = "not_found"
            message = "The requested resource was not found"
        elif response.status_code == status.HTTP_405_METHOD_NOT_ALLOWED:
            code = "method_not_allowed"
            message = "Method not allowed for this endpoint"
        elif response.status_code == status.HTTP_429_TOO_MANY_REQUESTS:
            code = "rate_limit_exceeded"
            message = "Too many requests. Please try again later"
        else:
            code = "api_error"
            message = "An error occurred while processing your request"
        
        return APIResponse.error(
            code=code,
            message=message,
            details=response.data,
            status_code=response.status_code,
            request_id=request_id
        )
    
    # Handle unexpected errors
    return APIResponse.error(
        code="internal_server_error",
        message="An unexpected error occurred. Please try again later",
        status_code=status.HTTP_500_INTERNAL_SERVER_ERROR,
        request_id=request_id
    )
```

## Step 6: Update Django Settings

Register your middleware and exception handler:

```python
# config/settings/base.py

# Add to MIDDLEWARE (order matters!)
MIDDLEWARE = [
    'django.middleware.security.SecurityMiddleware',
    'common.middleware.RequestIDMiddleware',  # Add early in the chain
    'django.contrib.sessions.middleware.SessionMiddleware',
    'django.middleware.common.CommonMiddleware',
    'django.middleware.csrf.CsrfViewMiddleware',
    'django.contrib.auth.middleware.AuthenticationMiddleware',
    'django.contrib.messages.middleware.MessageMiddleware',
    'django.middleware.clickjacking.XFrameOptionsMiddleware',
]

# Update REST Framework settings
REST_FRAMEWORK.update({
    'EXCEPTION_HANDLER': 'common.exceptions.custom_exception_handler',
})

# Logging configuration
LOGGING = {
    'version': 1,
    'disable_existing_loggers': False,
    'formatters': {
        'verbose': {
            'format': '{levelname} {asctime} {module} {process:d} {thread:d} {message}',
            'style': '{',
        },
        'json': {
            '()': 'pythonjsonlogger.jsonlogger.JsonFormatter',
            'format': '%(levelname)s %(asctime)s %(module)s %(process)d %(thread)d %(message)s'
        },
    },
    'handlers': {
        'console': {
            'level': 'INFO',
            'class': 'logging.StreamHandler',
            'formatter': 'json' if not DEBUG else 'verbose',
        },
        'file': {
            'level': 'ERROR',
            'class': 'logging.FileHandler',
            'filename': 'logs/error.log',
            'formatter': 'json',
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
        'common.exceptions': {
            'handlers': ['console', 'file'],
            'level': 'ERROR',
            'propagate': False,
        },
    },
}
```

## Step 7: Test Your Response Format

Create tests to ensure consistency:

```python
# tests/test_responses/test_api_responses.py
import pytest
from rest_framework.test import APIClient
from django.contrib.auth.models import User
from tests.factories import UserFactory, TaskFactory

@pytest.mark.django_db
class TestAPIResponseFormat:
    
    def test_success_response_format(self):
        """Test that success responses follow the correct format."""
        user = UserFactory()
        client = APIClient()
        client.force_authenticate(user=user)
        
        # Create a task
        response = client.post('/api/v1/tasks/', {
            'title': 'Test task',
            'description': 'Test description'
        })
        
        assert response.status_code == 201
        data = response.json()
        
        # Check response structure
        assert 'success' in data
        assert 'data' in data
        assert 'meta' in data
        assert data['success'] is True
        
        # Check meta fields
        meta = data['meta']
        assert 'request_id' in meta
        assert 'timestamp' in meta
        assert 'version' in meta
        
        # Check data structure
        task_data = data['data']
        assert 'id' in task_data
        assert task_data['title'] == 'Test task'
    
    def test_error_response_format(self):
        """Test that error responses follow the correct format."""
        user = UserFactory()
        client = APIClient()
        client.force_authenticate(user=user)
        
        # Try to create invalid task
        response = client.post('/api/v1/tasks/', {
            'title': '',  # Invalid: empty title
        })
        
        assert response.status_code == 400
        data = response.json()
        
        # Check response structure
        assert 'success' in data
        assert 'error' in data
        assert 'meta' in data
        assert data['success'] is False
        
        # Check error structure
        error = data['error']
        assert 'code' in error
        assert 'message' in error
        assert error['code'] == 'validation_failed'
    
    def test_paginated_response_format(self):
        """Test that paginated responses follow the correct format."""
        user = UserFactory()
        TaskFactory.create_batch(25, created_by=user)  # Create 25 tasks
        
        client = APIClient()
        client.force_authenticate(user=user)
        
        response = client.get('/api/v1/tasks/?page=1&per_page=10')
        
        assert response.status_code == 200
        data = response.json()
        
        # Check response structure
        assert 'success' in data
        assert 'data' in data
        assert 'meta' in data
        assert data['success'] is True
        
        # Check pagination meta
        meta = data['meta']
        assert 'pagination' in meta
        
        pagination = meta['pagination']
        assert pagination['page'] == 1
        assert pagination['per_page'] == 10
        assert pagination['total_count'] == 25
        assert pagination['has_next'] is True
        assert pagination['has_previous'] is False
        
        # Check data is an array
        assert isinstance(data['data'], list)
        assert len(data['data']) == 10
```

## Step 8: Document Response Formats

Create clear documentation for your API consumers:

```python
# apps/tasks/api/v1/views.py (add OpenAPI documentation)
from drf_spectacular.utils import extend_schema, OpenApiResponse, OpenApiExample

class TaskListCreateView(generics.GenericAPIView):
    
    @extend_schema(
        summary="List user tasks",
        description="Retrieve a paginated list of tasks for the authenticated user",
        responses={
            200: OpenApiResponse(
                description="Success response with paginated tasks",
                examples=[
                    OpenApiExample(
                        "Success Response",
                        value={
                            "success": True,
                            "data": [
                                {
                                    "id": 1,
                                    "title": "Complete project",
                                    "description": "Finish the DRF project",
                                    "completed": False,
                                    "created_at": "2024-01-15T10:30:00Z"
                                }
                            ],
                            "meta": {
                                "request_id": "req_123abc",
                                "timestamp": "2024-01-15T10:30:00Z",
                                "version": "v1",
                                "pagination": {
                                    "page": 1,
                                    "per_page": 20,
                                    "total_count": 25,
                                    "has_next": True
                                }
                            }
                        }
                    )
                ]
            ),
            400: OpenApiResponse(
                description="Bad request",
                examples=[
                    OpenApiExample(
                        "Validation Error",
                        value={
                            "success": False,
                            "error": {
                                "code": "validation_failed",
                                "message": "The provided data is invalid",
                                "details": {
                                    "title": ["This field is required"]
                                }
                            },
                            "meta": {
                                "request_id": "req_456def",
                                "timestamp": "2024-01-15T10:30:00Z"
                            }
                        }
                    )
                ]
            )
        }
    )
    def get(self, request):
        # Implementation...
```

## Benefits of This Approach

### 1. **Consistency**
- All responses follow the same format
- Clients know exactly what to expect
- Easy to build generic error handling

### 2. **Debugging**
- Request IDs help trace issues across logs
- Timestamps help with debugging timing issues
- Clear error codes make troubleshooting easier

### 3. **Client-Friendly**
- Success/failure is always clear
- Pagination metadata helps build UI
- Error details guide users to fixes

### 4. **Monitoring**
- Request IDs enable distributed tracing
- Consistent error codes improve monitoring
- Structured logging improves observability

## Common Error Codes to Use

Create a standard set of error codes:

```python
# common/error_codes.py
class ErrorCodes:
    # Validation errors (4xx)
    VALIDATION_FAILED = "validation_failed"
    INVALID_INPUT = "invalid_input"
    MISSING_FIELD = "missing_field"
    
    # Authentication errors (401)
    AUTHENTICATION_REQUIRED = "authentication_required"
    INVALID_CREDENTIALS = "invalid_credentials"
    TOKEN_EXPIRED = "token_expired"
    
    # Authorization errors (403)
    PERMISSION_DENIED = "permission_denied"
    INSUFFICIENT_PRIVILEGES = "insufficient_privileges"
    
    # Not found errors (404)
    NOT_FOUND = "not_found"
    RESOURCE_NOT_FOUND = "resource_not_found"
    
    # Rate limiting (429)
    RATE_LIMIT_EXCEEDED = "rate_limit_exceeded"
    
    # Server errors (5xx)
    INTERNAL_SERVER_ERROR = "internal_server_error"
    SERVICE_UNAVAILABLE = "service_unavailable"
    
    # Business logic errors
    INSUFFICIENT_FUNDS = "insufficient_funds"
    DUPLICATE_RESOURCE = "duplicate_resource"
    OPERATION_NOT_ALLOWED = "operation_not_allowed"
```

## Pro Tips 💡

1. **Be consistent**: Once you choose a format, stick to it everywhere
2. **Include request IDs**: They're invaluable for debugging production issues
3. **Use meaningful error codes**: Avoid generic "error" codes
4. **Document everything**: Your API consumers will thank you
5. **Version your responses**: Include API version in metadata
6. **Test your formats**: Write tests to ensure consistency
7. **Consider caching**: Add cache headers to appropriate responses

---

**Next Recipe:** [Serializers →](04-serializers.md)