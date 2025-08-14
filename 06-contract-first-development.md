# Recipe 6: Contract-First Development 📋

> Design your API contract first, then build to match it perfectly

## What You'll Learn

By the end of this recipe, you'll know how to:

- ✅ Design APIs with OpenAPI specifications first
- ✅ Use Prism to mock your API before writing code
- ✅ Validate your implementation against the contract
- ✅ Test your API automatically with Schemathesis
- ✅ Maintain contract-code alignment over time
- ✅ Build APIs that clients can actually use

## The Problem

Most developers build APIs backwards - code first, documentation later:

```python
# ❌ BAD: Code-first approach
def create_user(request):
    # Write the code first
    # Figure out the API shape as we go
    # Document it later (maybe never)
    pass
```

This leads to:
- **Inconsistent APIs** - each endpoint works differently
- **Poor client experience** - unclear requirements and responses
- **Integration delays** - frontend waits for backend to be "done"
- **Breaking changes** - no clear contract to follow

## The Solution: Contract-First Development

**Design the API contract first.** Then build code that perfectly matches it.

## Why Contract-First?

### 🎯 **Clear Requirements**
The OpenAPI spec becomes your single source of truth for what the API should do.

### 🚀 **Parallel Development**
Frontend and backend teams can work simultaneously using mocked APIs.

### 🔒 **Prevents Breaking Changes**
Changes to the contract are explicit and reviewable.

### 📊 **Better Testing**
Automated tests ensure your code matches the contract.

### 🤝 **Happy Clients**
Clients know exactly what to expect - no surprises.

## Step 1: Install the Toolchain

```bash
# Install Prism for API mocking
npm install -g @stoplight/prism-cli

# Install Schemathesis for contract testing  
pip install schemathesis

# Install OpenAPI tools
pip install openapi-spec-validator
```

## Step 2: Design Your API Contract

Create your OpenAPI specification **before** writing any code:

```yaml
# api-spec.yml
openapi: 3.0.3
info:
  title: Task Management API
  description: A simple task management API following contract-first principles
  version: 1.0.0
  contact:
    name: API Team
    email: api-team@company.com

servers:
  - url: https://api.tasks.com/v1
    description: Production server
  - url: https://staging-api.tasks.com/v1  
    description: Staging server
  - url: http://localhost:8000/api/v1
    description: Development server

paths:
  /tasks:
    get:
      summary: List tasks
      description: Retrieve a paginated list of tasks for the authenticated user
      operationId: listTasks
      tags:
        - Tasks
      parameters:
        - name: page
          in: query
          description: Page number for pagination
          required: false
          schema:
            type: integer
            minimum: 1
            default: 1
        - name: per_page
          in: query
          description: Number of items per page
          required: false
          schema:
            type: integer
            minimum: 1
            maximum: 100
            default: 20
        - name: status
          in: query
          description: Filter tasks by completion status
          required: false
          schema:
            type: string
            enum: [completed, pending, all]
            default: all
        - name: priority
          in: query
          description: Filter tasks by priority
          required: false
          schema:
            type: string
            enum: [low, medium, high]
      responses:
        '200':
          description: Tasks retrieved successfully
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/TaskListResponse'
              examples:
                success:
                  summary: Successful response with tasks
                  value:
                    success: true
                    data:
                      - id: 1
                        title: "Complete project documentation"
                        description: "Write comprehensive API documentation"
                        completed: false
                        priority: high
                        due_date: "2024-02-15T18:00:00Z"
                        created_at: "2024-01-15T10:00:00Z"
                        updated_at: "2024-01-15T10:00:00Z"
                    meta:
                      request_id: "req_123abc"
                      timestamp: "2024-01-15T10:00:00Z"
                      version: "v1"
                      pagination:
                        page: 1
                        per_page: 20
                        total_pages: 3
                        total_count: 47
                        has_next: true
                        has_previous: false
        '400':
          description: Bad request - invalid parameters
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/ErrorResponse'
        '401':
          description: Unauthorized - authentication required
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/ErrorResponse'
        '429':
          description: Too many requests
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/ErrorResponse'

    post:
      summary: Create a new task
      description: Create a new task for the authenticated user
      operationId: createTask
      tags:
        - Tasks
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/TaskCreateRequest'
            examples:
              simple_task:
                summary: Simple task creation
                value:
                  title: "Review pull requests"
                  description: "Review all pending pull requests"
                  priority: "medium"
              urgent_task:
                summary: Urgent task with due date
                value:
                  title: "Fix critical bug"
                  description: "Production issue needs immediate attention"
                  priority: "high"
                  due_date: "2024-01-16T23:59:59Z"
      responses:
        '201':
          description: Task created successfully
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/TaskResponse'
        '400':
          description: Bad request - validation failed
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/ValidationErrorResponse'
        '401':
          description: Unauthorized
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/ErrorResponse'

  /tasks/{task_id}:
    get:
      summary: Get a specific task
      description: Retrieve details for a specific task
      operationId: getTask
      tags:
        - Tasks
      parameters:
        - name: task_id
          in: path
          required: true
          description: The unique identifier of the task
          schema:
            type: integer
            minimum: 1
      responses:
        '200':
          description: Task retrieved successfully
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/TaskResponse'
        '404':
          description: Task not found
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/ErrorResponse'
        '401':
          description: Unauthorized
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/ErrorResponse'

    put:
      summary: Update a task
      description: Update an existing task
      operationId: updateTask
      tags:
        - Tasks
      parameters:
        - name: task_id
          in: path
          required: true
          schema:
            type: integer
            minimum: 1
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/TaskUpdateRequest'
      responses:
        '200':
          description: Task updated successfully
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/TaskResponse'
        '400':
          description: Bad request - validation failed
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/ValidationErrorResponse'
        '404':
          description: Task not found
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/ErrorResponse'
        '401':
          description: Unauthorized
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/ErrorResponse'

    delete:
      summary: Delete a task
      description: Delete an existing task
      operationId: deleteTask
      tags:
        - Tasks
      parameters:
        - name: task_id
          in: path
          required: true
          schema:
            type: integer
            minimum: 1
      responses:
        '204':
          description: Task deleted successfully
        '404':
          description: Task not found
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/ErrorResponse'
        '401':
          description: Unauthorized
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/ErrorResponse'

components:
  securitySchemes:
    BearerAuth:
      type: http
      scheme: bearer
      bearerFormat: JWT
      description: JWT token obtained from the authentication endpoint

  schemas:
    Task:
      type: object
      required:
        - id
        - title
        - completed
        - priority
        - created_at
        - updated_at
      properties:
        id:
          type: integer
          description: Unique identifier for the task
          example: 1
        title:
          type: string
          description: Task title
          minLength: 1
          maxLength: 200
          example: "Complete project documentation"
        description:
          type: string
          description: Detailed task description
          maxLength: 1000
          example: "Write comprehensive API documentation with examples"
        completed:
          type: boolean
          description: Whether the task is completed
          example: false
        priority:
          type: string
          enum: [low, medium, high]
          description: Task priority level
          example: "high"
        due_date:
          type: string
          format: date-time
          description: When the task is due (ISO 8601 format)
          nullable: true
          example: "2024-02-15T18:00:00Z"
        created_at:
          type: string
          format: date-time
          description: When the task was created
          example: "2024-01-15T10:00:00Z"
        updated_at:
          type: string
          format: date-time
          description: When the task was last updated
          example: "2024-01-15T10:00:00Z"

    TaskCreateRequest:
      type: object
      required:
        - title
      properties:
        title:
          type: string
          description: Task title
          minLength: 1
          maxLength: 200
          example: "Complete project documentation"
        description:
          type: string
          description: Task description
          maxLength: 1000
          example: "Write comprehensive API documentation"
        priority:
          type: string
          enum: [low, medium, high]
          default: medium
          description: Task priority
          example: "high"
        due_date:
          type: string
          format: date-time
          description: Due date in ISO 8601 format
          nullable: true
          example: "2024-02-15T18:00:00Z"

    TaskUpdateRequest:
      type: object
      properties:
        title:
          type: string
          minLength: 1
          maxLength: 200
          example: "Updated task title"
        description:
          type: string
          maxLength: 1000
          example: "Updated task description"
        completed:
          type: boolean
          example: true
        priority:
          type: string
          enum: [low, medium, high]
          example: "medium"
        due_date:
          type: string
          format: date-time
          nullable: true
          example: "2024-02-20T18:00:00Z"

    TaskResponse:
      type: object
      required:
        - success
        - data
        - meta
      properties:
        success:
          type: boolean
          example: true
        data:
          $ref: '#/components/schemas/Task'
        meta:
          $ref: '#/components/schemas/ResponseMeta'

    TaskListResponse:
      type: object
      required:
        - success
        - data
        - meta
      properties:
        success:
          type: boolean
          example: true
        data:
          type: array
          items:
            $ref: '#/components/schemas/Task'
        meta:
          allOf:
            - $ref: '#/components/schemas/ResponseMeta'
            - type: object
              properties:
                pagination:
                  $ref: '#/components/schemas/PaginationMeta'

    ErrorResponse:
      type: object
      required:
        - success
        - error
        - meta
      properties:
        success:
          type: boolean
          example: false
        error:
          type: object
          required:
            - code
            - message
          properties:
            code:
              type: string
              description: Machine-readable error code
              example: "task_not_found"
            message:
              type: string
              description: Human-readable error message
              example: "The requested task does not exist"
            details:
              type: object
              description: Additional error context
              additionalProperties: true
        meta:
          $ref: '#/components/schemas/ResponseMeta'

    ValidationErrorResponse:
      type: object
      required:
        - success
        - error
        - meta
      properties:
        success:
          type: boolean
          example: false
        error:
          type: object
          required:
            - code
            - message
          properties:
            code:
              type: string
              example: "validation_failed"
            message:
              type: string
              example: "The provided data is invalid"
            details:
              type: object
              description: Field-level validation errors
              additionalProperties:
                type: array
                items:
                  type: string
              example:
                title: ["This field is required"]
                due_date: ["Date must be in the future"]
        meta:
          $ref: '#/components/schemas/ResponseMeta'

    ResponseMeta:
      type: object
      required:
        - request_id
        - timestamp
        - version
      properties:
        request_id:
          type: string
          description: Unique request identifier for tracing
          example: "req_123abc456"
        timestamp:
          type: string
          format: date-time
          description: Response timestamp
          example: "2024-01-15T10:00:00Z"
        version:
          type: string
          description: API version
          example: "v1"

    PaginationMeta:
      type: object
      required:
        - page
        - per_page
        - total_pages
        - total_count
        - has_next
        - has_previous
      properties:
        page:
          type: integer
          description: Current page number
          minimum: 1
          example: 1
        per_page:
          type: integer
          description: Number of items per page
          minimum: 1
          maximum: 100
          example: 20
        total_pages:
          type: integer
          description: Total number of pages
          minimum: 0
          example: 3
        total_count:
          type: integer
          description: Total number of items
          minimum: 0
          example: 47
        has_next:
          type: boolean
          description: Whether there is a next page
          example: true
        has_previous:
          type: boolean
          description: Whether there is a previous page
          example: false

security:
  - BearerAuth: []

tags:
  - name: Tasks
    description: Task management operations
```

## Step 3: Mock Your API with Prism

Start your mock server **before** writing any backend code:

```bash
# Start Prism mock server
prism mock api-spec.yml --port 3000 --host 0.0.0.0

# Test your mocked API
curl http://localhost:3000/api/v1/tasks
curl -X POST http://localhost:3000/api/v1/tasks \
  -H "Content-Type: application/json" \
  -d '{"title": "Test task", "priority": "high"}'
```

## Step 4: Frontend Development (Parallel)

While you build the backend, frontend developers can use the mock:

```javascript
// Frontend can start immediately with the mock
const API_BASE = process.env.NODE_ENV === 'development' 
  ? 'http://localhost:3000/api/v1'  // Prism mock
  : 'https://api.tasks.com/v1';     // Real API

class TaskAPI {
  async getTasks(page = 1, perPage = 20) {
    const response = await fetch(`${API_BASE}/tasks?page=${page}&per_page=${perPage}`, {
      headers: {
        'Authorization': `Bearer ${this.getToken()}`,
        'Content-Type': 'application/json'
      }
    });
    
    const data = await response.json();
    
    if (!data.success) {
      throw new Error(data.error.message);
    }
    
    return {
      tasks: data.data,
      pagination: data.meta.pagination
    };
  }

  async createTask(taskData) {
    const response = await fetch(`${API_BASE}/tasks`, {
      method: 'POST',
      headers: {
        'Authorization': `Bearer ${this.getToken()}`,
        'Content-Type': 'application/json'
      },
      body: JSON.stringify(taskData)
    });
    
    const data = await response.json();
    
    if (!data.success) {
      if (data.error.code === 'validation_failed') {
        throw new ValidationError(data.error.details);
      }
      throw new Error(data.error.message);
    }
    
    return data.data;
  }
}
```

## Step 5: Build Backend to Match Contract

Now implement your Django views to **exactly** match the spec:

```python
# apps/tasks/api/v1/views.py
from rest_framework import status
from rest_framework.decorators import api_view, permission_classes
from rest_framework.permissions import IsAuthenticated
from drf_spectacular.utils import extend_schema, OpenApiParameter, OpenApiExample
from drf_spectacular.openapi import AutoSchema

from common.responses import APIResponse
from ...services import create_task, update_task, delete_task, TaskNotFound
from ...selectors import list_user_tasks, get_user_task
from .serializers import TaskCreateSerializer, TaskUpdateSerializer, TaskSerializer

class TaskListCreateView(APIView):
    permission_classes = [IsAuthenticated]
    
    @extend_schema(
        operation_id='listTasks',
        summary='List tasks',
        description='Retrieve a paginated list of tasks for the authenticated user',
        parameters=[
            OpenApiParameter(
                name='page',
                type=int,
                location=OpenApiParameter.QUERY,
                description='Page number for pagination',
                default=1
            ),
            OpenApiParameter(
                name='per_page', 
                type=int,
                location=OpenApiParameter.QUERY,
                description='Number of items per page',
                default=20
            ),
            OpenApiParameter(
                name='status',
                type=str,
                location=OpenApiParameter.QUERY,
                description='Filter tasks by completion status',
                enum=['completed', 'pending', 'all'],
                default='all'
            ),
            OpenApiParameter(
                name='priority',
                type=str,
                location=OpenApiParameter.QUERY, 
                description='Filter tasks by priority',
                enum=['low', 'medium', 'high']
            ),
        ],
        responses={
            200: TaskSerializer(many=True),
            400: OpenApiExample('Bad Request', value={
                'success': False,
                'error': {
                    'code': 'invalid_parameters',
                    'message': 'Invalid query parameters provided'
                }
            }),
            401: OpenApiExample('Unauthorized', value={
                'success': False,
                'error': {
                    'code': 'authentication_required',
                    'message': 'Authentication credentials were not provided'
                }
            }),
        },
        tags=['Tasks']
    )
    def get(self, request):
        """List tasks with filtering and pagination."""
        # Validate query parameters exactly as specified
        try:
            page = int(request.GET.get('page', 1))
            per_page = int(request.GET.get('per_page', 20))
            status_filter = request.GET.get('status', 'all')
            priority_filter = request.GET.get('priority')
        except ValueError:
            return APIResponse.error(
                code='invalid_parameters',
                message='Invalid query parameters provided',
                status_code=status.HTTP_400_BAD_REQUEST,
                request_id=request.id
            )
        
        # Validate enum values exactly as in spec
        if status_filter not in ['completed', 'pending', 'all']:
            return APIResponse.error(
                code='invalid_parameters',
                message='Status must be one of: completed, pending, all',
                status_code=status.HTTP_400_BAD_REQUEST,
                request_id=request.id
            )
        
        if priority_filter and priority_filter not in ['low', 'medium', 'high']:
            return APIResponse.error(
                code='invalid_parameters', 
                message='Priority must be one of: low, medium, high',
                status_code=status.HTTP_400_BAD_REQUEST,
                request_id=request.id
            )
        
        # Validate pagination bounds as in spec
        if page < 1:
            return APIResponse.error(
                code='invalid_parameters',
                message='Page must be greater than 0',
                status_code=status.HTTP_400_BAD_REQUEST,
                request_id=request.id
            )
        
        if per_page < 1 or per_page > 100:
            return APIResponse.error(
                code='invalid_parameters',
                message='Per page must be between 1 and 100',
                status_code=status.HTTP_400_BAD_REQUEST,
                request_id=request.id
            )
        
        # Get filtered tasks
        tasks_queryset = list_user_tasks(
            user_id=request.user.id,
            status_filter=status_filter,
            priority_filter=priority_filter
        )
        
        # Paginate exactly as specified in contract
        paginator = Paginator(tasks_queryset, per_page)
        try:
            page_obj = paginator.page(page)
        except PageNotAnInteger:
            page_obj = paginator.page(1)
        except EmptyPage:
            return APIResponse.paginated(
                data=[],
                page=page,
                per_page=per_page,
                total_count=paginator.count,
                request_id=request.id
            )
        
        # Serialize data exactly as contract specifies
        serializer = TaskSerializer(page_obj, many=True)
        
        return APIResponse.paginated(
            data=serializer.data,
            page=page,
            per_page=per_page,
            total_count=paginator.count,
            request_id=request.id
        )
    
    @extend_schema(
        operation_id='createTask',
        summary='Create a new task',
        description='Create a new task for the authenticated user',
        request=TaskCreateSerializer,
        responses={
            201: TaskSerializer,
            400: 'Validation failed',
            401: 'Unauthorized',
        },
        examples=[
            OpenApiExample(
                'Simple task creation',
                value={
                    'title': 'Review pull requests',
                    'description': 'Review all pending pull requests',
                    'priority': 'medium'
                }
            ),
            OpenApiExample(
                'Urgent task with due date',
                value={
                    'title': 'Fix critical bug',
                    'description': 'Production issue needs immediate attention',
                    'priority': 'high',
                    'due_date': '2024-01-16T23:59:59Z'
                }
            )
        ],
        tags=['Tasks']
    )
    def post(self, request):
        """Create a new task."""
        # Validate exactly as contract specifies
        serializer = TaskCreateSerializer(data=request.data)
        
        if not serializer.is_valid():
            return APIResponse.error(
                code='validation_failed',
                message='The provided data is invalid',
                details=serializer.errors,
                status_code=status.HTTP_400_BAD_REQUEST,
                request_id=request.id
            )
        
        # Create task via service
        try:
            task = create_task(
                user_id=request.user.id,
                **serializer.validated_data
            )
        except ValueError as e:
            return APIResponse.error(
                code='business_rule_violation',
                message=str(e),
                status_code=status.HTTP_400_BAD_REQUEST,
                request_id=request.id
            )
        
        # Return exactly as contract specifies
        return APIResponse.success(
            data=TaskSerializer(task).data,
            status_code=status.HTTP_201_CREATED,
            request_id=request.id
        )
```

## Step 6: Contract Testing with Schemathesis

Test that your implementation matches the contract:

```python
# tests/test_contract/test_api_contract.py
import schemathesis
from hypothesis import settings, HealthCheck

# Load schema and create test suite
schema = schemathesis.from_path("api-spec.yml")

@schema.parametrize()
@settings(
    max_examples=50,
    deadline=5000,  # 5 second timeout
    suppress_health_check=[HealthCheck.too_slow]
)
def test_api_contract(case):
    """Test that API implementation matches the OpenAPI contract."""
    # Schemathesis will automatically:
    # 1. Generate test cases based on your OpenAPI spec
    # 2. Make requests to your API
    # 3. Validate responses match the contract
    
    response = case.call_wsgi(application=application)
    case.validate_response(response)

# Run specific operation tests
@schema.parametrize(endpoint="/tasks", method="GET")
def test_list_tasks_contract(case):
    """Test that task listing matches contract."""
    response = case.call_wsgi(application=application)
    case.validate_response(response)

@schema.parametrize(endpoint="/tasks", method="POST") 
def test_create_task_contract(case):
    """Test that task creation matches contract."""
    response = case.call_wsgi(application=application)
    case.validate_response(response)
```

Run contract tests:

```bash
# Run all contract tests
pytest tests/test_contract/

# Run Schemathesis against live API
schemathesis run api-spec.yml --base-url http://localhost:8000/api/v1

# Run with authentication
schemathesis run api-spec.yml \
  --base-url http://localhost:8000/api/v1 \
  --header "Authorization: Bearer your-test-token"

# Generate test report
schemathesis run api-spec.yml \
  --base-url http://localhost:8000/api/v1 \
  --report=html \
  --output-file=contract-test-report.html
```

## Step 7: Continuous Contract Validation

### Pre-commit Hook

```bash
#!/bin/bash
# .git/hooks/pre-commit

echo "Validating OpenAPI contract..."

# Validate spec syntax
openapi-spec-validator api-spec.yml

if [ $? -ne 0 ]; then
    echo "❌ OpenAPI specification is invalid"
    exit 1
fi

echo "✅ OpenAPI specification is valid"

# Run contract tests
echo "Running contract tests..."
pytest tests/test_contract/ -v

if [ $? -ne 0 ]; then
    echo "❌ Contract tests failed"
    exit 1
fi

echo "✅ Contract tests passed"
```

### CI/CD Pipeline

```yaml
# .github/workflows/contract-tests.yml
name: Contract Tests

on: [push, pull_request]

jobs:
  contract-validation:
    runs-on: ubuntu-latest
    
    steps:
    - uses: actions/checkout@v3
    
    - name: Set up Python
      uses: actions/setup-python@v4
      with:
        python-version: '3.11'
    
    - name: Install dependencies
      run: |
        pip install openapi-spec-validator schemathesis
        pip install -r requirements/test.txt
    
    - name: Validate OpenAPI spec
      run: openapi-spec-validator api-spec.yml
    
    - name: Start test server
      run: |
        python manage.py migrate
        python manage.py runserver &
        sleep 5
    
    - name: Run contract tests
      run: |
        schemathesis run api-spec.yml \
          --base-url http://localhost:8000/api/v1 \
          --header "Authorization: Bearer ${{ secrets.TEST_TOKEN }}"
    
    - name: Generate contract report
      if: always()
      run: |
        schemathesis run api-spec.yml \
          --base-url http://localhost:8000/api/v1 \
          --report=html \
          --output-file=contract-report.html
    
    - name: Upload contract report
      if: always()
      uses: actions/upload-artifact@v3
      with:
        name: contract-test-report
        path: contract-report.html
```

## Step 8: Contract Evolution

### Breaking vs Non-Breaking Changes

**✅ Non-Breaking Changes (Safe):**
- Adding new optional fields to responses
- Adding new endpoints
- Adding new optional query parameters
- Making required fields optional
- Expanding enum values (with care)

**❌ Breaking Changes (Require New Version):**
- Removing fields from responses
- Changing field types
- Making optional fields required
- Removing endpoints
- Changing URL structure

### Contract Change Process

```yaml
# Example: Adding a new optional field
paths:
  /tasks/{task_id}:
    get:
      responses:
        '200':
          content:
            application/json:
              schema:
                type: object
                properties:
                  # ... existing fields
                  estimated_hours:  # NEW: Optional field
                    type: number
                    format: float
                    description: "Estimated hours to complete"
                    example: 2.5
                    # This is safe - existing clients will ignore it
```

### Version Management

```yaml
# When breaking changes are needed, create v2:
openapi: 3.0.3
info:
  title: Task Management API
  version: 2.0.0  # Major version bump

servers:
  - url: https://api.tasks.com/v2  # New version path
```

## Step 9: Advanced Contract Patterns

### Conditional Responses

```yaml
responses:
  '200':
    description: Task retrieved successfully
    content:
      application/json:
        schema:
          oneOf:
            - $ref: '#/components/schemas/TaskResponse'      # Normal task
            - $ref: '#/components/schemas/ArchiveTaskResponse'  # Archived task
        examples:
          active_task:
            summary: Active task
            value:
              success: true
              data:
                id: 1
                title: "Active task"
                status: "active"
          archived_task:
            summary: Archived task  
            value:
              success: true
              data:
                id: 2
                title: "Archived task"
                status: "archived"
                archived_at: "2024-01-10T10:00:00Z"
```

### Webhooks in Contract

```yaml
webhooks:
  taskCompleted:
    post:
      summary: Task completion notification
      description: Sent when a task is marked as completed
      requestBody:
        content:
          application/json:
            schema:
              type: object
              properties:
                event:
                  type: string
                  enum: [task.completed]
                data:
                  $ref: '#/components/schemas/Task'
                timestamp:
                  type: string
                  format: date-time
      responses:
        '200':
          description: Webhook received successfully
```

## Benefits of This Approach

### 🎯 **Consistency**
All endpoints follow the same patterns defined in the contract.

### 🚀 **Faster Development** 
Frontend and backend teams work in parallel, no waiting.

### 🔒 **Fewer Bugs**
Automated testing catches contract violations before deployment.

### 📊 **Better Documentation**
The contract IS the documentation - always up to date.

### 🤝 **Happy Clients**
APIs behave exactly as documented, no surprises.

## Tools Summary

- **OpenAPI 3.0**: Write your contract
- **Prism**: Mock your API during development
- **Schemathesis**: Test contract compliance automatically
- **openapi-spec-validator**: Validate spec syntax
- **drf-spectacular**: Generate Django views that match contract

## Pro Tips 💡

1. **Design APIs for humans**: Clear field names, helpful descriptions
2. **Use examples liberally**: Show exactly what requests/responses look like
3. **Version carefully**: Understand breaking vs non-breaking changes
4. **Automate everything**: Contract validation should be in CI/CD
5. **Start simple**: Add complexity gradually as you learn
6. **Get feedback early**: Share mock APIs with frontend teams
7. **Keep contracts in version control**: Track changes over time

---

**Next Recipe:** [Database Queries →](07-database-queries.md)