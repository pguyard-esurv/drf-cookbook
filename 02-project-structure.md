# Recipe 2: Project Structure 📁

> Organise your code like a pro from day one

## What You'll Learn

By the end of this recipe, you'll know how to:

- ✅ Structure a DRF project for maintainability
- ✅ Separate concerns with services, selectors, and repositories
- ✅ Organise code by business domain (not technical layers)
- ✅ Scale from small to large teams

## The Problem

Most Django tutorials teach you to put everything in `models.py`, `views.py`, and `serializers.py`.
This works for simple projects, but quickly becomes unmaintainable:

```python
# ❌ DON'T DO THIS - Everything in views.py
class OrderCreateView(APIView):
    def post(self, request):
        # 50 lines of validation
        # 30 lines of business logic
        # 20 lines of email sending
        # 10 lines of logging
        # This becomes a nightmare!
```

## The Solution: Domain-Driven Structure

Organise by **what your app does** (business domains), not by **how Django works** (technical layers).

## Step 1: The Recommended Structure

```text
your_project/
├── config/                          # Project settings
│   ├── settings/
│   │   ├── __init__.py
│   │   ├── base.py
│   │   ├── local.py
│   │   └── production.py
│   ├── urls.py
│   └── wsgi.py
├── apps/                            # Business domains
│   ├── users/                       # User management
│   │   ├── __init__.py
│   │   ├── models.py
│   │   ├── services.py             # Business logic
│   │   ├── selectors.py            # Query helpers
│   │   ├── tasks.py                # Async tasks
│   │   └── api/
│   │       └── v1/
│   │           ├── serializers.py
│   │           ├── views.py
│   │           ├── urls.py
│   │           ├── filters.py
│   │           └── permissions.py
│   ├── orders/                      # Order management
│   │   ├── models.py
│   │   ├── services.py
│   │   ├── selectors.py
│   │   └── api/
│   │       └── v1/
│   │           ├── serializers.py
│   │           ├── views.py
│   │           └── urls.py
│   └── notifications/               # Cross-cutting concern
│       ├── models.py
│       ├── services.py
│       └── tasks.py
├── common/                          # Shared utilities
│   ├── __init__.py
│   ├── exceptions.py               # Custom exceptions
│   ├── pagination.py              # Pagination classes
│   ├── permissions.py             # Reusable permissions
│   ├── responses.py               # Response formatters
│   └── middleware.py              # Custom middleware
├── tests/                          # All tests here
│   ├── __init__.py
│   ├── conftest.py                # Pytest configuration
│   ├── factories/                 # Test data factories
│   │   ├── user_factory.py
│   │   └── order_factory.py
│   ├── test_users/
│   └── test_orders/
└── requirements/
    ├── base.txt
    ├── local.txt
    └── production.txt
```

## Step 2: The Three-Layer Pattern

### Layer 1: Models (Data)

Models handle **data persistence only**. Keep them simple:

```python
# apps/orders/models.py
from django.db import models
from django.contrib.auth.models import User

class Order(models.Model):
    STATUS_CHOICES = [
        ('pending', 'Pending'),
        ('processing', 'Processing'),
        ('completed', 'Completed'),
        ('cancelled', 'Cancelled'),
    ]
    
    user = models.ForeignKey(User, on_delete=models.CASCADE)
    total_amount = models.DecimalField(max_digits=10, decimal_places=2)
    status = models.CharField(max_length=20, choices=STATUS_CHOICES, default='pending')
    created_at = models.DateTimeField(auto_now_add=True)
    updated_at = models.DateTimeField(auto_now=True)

    class Meta:
        ordering = ['-created_at']

    def __str__(self):
        return f"Order {self.id} - {self.user.username}"
```

**What NOT to put in models:**
- Complex business logic
- External API calls
- Email sending
- File processing

### Layer 2: Selectors (Read Operations)

Selectors handle **all read operations** with proper optimisation:

```python
# apps/orders/selectors.py
from django.db.models import QuerySet, Prefetch
from .models import Order, OrderItem

def list_orders_for_user(*, user_id: int) -> QuerySet[Order]:
    """
    Get all orders for a specific user with optimised queries.
    """
    return (
        Order.objects
        .filter(user_id=user_id)
        .select_related('user')
        .prefetch_related(
            Prefetch(
                'items',
                queryset=OrderItem.objects.select_related('product')
            )
        )
        .order_by('-created_at')
    )

def get_order_by_id(*, order_id: int, user_id: int) -> Order:
    """
    Get a specific order for a user.
    """
    return (
        Order.objects
        .select_related('user')
        .prefetch_related('items__product')
        .get(id=order_id, user_id=user_id)
    )
```

**Why selectors?**
- All database optimisations in one place
- Easy to test and reuse
- Prevents N+1 queries
- Clear separation between reads and writes

### Layer 3: Services (Write Operations & Business Logic)

Services handle **all business logic and write operations**:

```python
# apps/orders/services.py
from django.db import transaction
from django.core.exceptions import ValidationError
from typing import Dict, Any
from .models import Order, OrderItem
from .selectors import get_order_by_id
from apps.notifications.services import send_order_confirmation

class InsufficientStock(Exception):
    """Raised when there's not enough stock for an order."""
    pass

class InvalidOrderStatus(Exception):
    """Raised when trying to perform invalid status transitions."""
    pass

@transaction.atomic
def create_order(*, user_id: int, items: list[Dict[str, Any]]) -> Order:
    """
    Create a new order with validation and stock checking.
    
    Args:
        user_id: ID of the user creating the order
        items: List of items with 'product_id' and 'quantity'
    
    Returns:
        Created Order instance
        
    Raises:
        InsufficientStock: When not enough stock available
        ValidationError: When validation fails
    """
    total_amount = 0
    order_items = []
    
    # Validate stock and calculate total
    for item_data in items:
        product_id = item_data['product_id']
        quantity = item_data['quantity']
        
        # Check stock (this would query your inventory system)
        if not _check_stock(product_id, quantity):
            raise InsufficientStock(f"Not enough stock for product {product_id}")
        
        # Calculate price
        price = _get_product_price(product_id)
        total_amount += price * quantity
        
        order_items.append({
            'product_id': product_id,
            'quantity': quantity,
            'unit_price': price
        })
    
    # Create order
    order = Order.objects.create(
        user_id=user_id,
        total_amount=total_amount,
        status='pending'
    )
    
    # Create order items
    for item_data in order_items:
        OrderItem.objects.create(
            order=order,
            **item_data
        )
    
    # Send confirmation (async)
    send_order_confirmation.delay(order.id)
    
    return order

@transaction.atomic
def update_order_status(*, order_id: int, user_id: int, new_status: str) -> Order:
    """
    Update order status with business rules validation.
    """
    order = get_order_by_id(order_id=order_id, user_id=user_id)
    
    # Business rule: Can't change completed orders
    if order.status == 'completed':
        raise InvalidOrderStatus("Cannot change status of completed orders")
    
    # Business rule: Can't go directly from pending to completed
    if order.status == 'pending' and new_status == 'completed':
        raise InvalidOrderStatus("Orders must be processed before completion")
    
    order.status = new_status
    order.save(update_fields=['status', 'updated_at'])
    
    return order

# Helper functions (private to this module)
def _check_stock(product_id: int, quantity: int) -> bool:
    """Check if enough stock is available."""
    # Implementation details...
    pass

def _get_product_price(product_id: int) -> Decimal:
    """Get current product price."""
    # Implementation details...
    pass
```

**Why services?**
- All business logic in one place
- Easy to test complex workflows
- Reusable across different views/APIs
- Database transactions handled properly

## Step 3: Thin Views (HTTP Layer)

Views should only handle HTTP concerns:

```python
# apps/orders/api/v1/views.py
from rest_framework import generics, status
from rest_framework.response import Response
from rest_framework.permissions import IsAuthenticated
from drf_spectacular.utils import extend_schema

from .serializers import OrderCreateSerializer, OrderSerializer
from ...services import create_order, update_order_status, InsufficientStock
from ...selectors import list_orders_for_user, get_order_by_id

class OrderListCreateView(generics.ListCreateAPIView):
    """
    List orders for the current user or create a new order.
    """
    permission_classes = [IsAuthenticated]
    
    def get_serializer_class(self):
        if self.request.method == 'POST':
            return OrderCreateSerializer
        return OrderSerializer
    
    def get_queryset(self):
        return list_orders_for_user(user_id=self.request.user.id)
    
    @extend_schema(
        summary="Create a new order",
        description="Create a new order with items and automatic stock validation"
    )
    def post(self, request):
        serializer = OrderCreateSerializer(data=request.data)
        serializer.is_valid(raise_exception=True)
        
        try:
            order = create_order(
                user_id=request.user.id,
                items=serializer.validated_data['items']
            )
        except InsufficientStock as e:
            return Response(
                {'error': 'insufficient_stock', 'message': str(e)},
                status=status.HTTP_400_BAD_REQUEST
            )
        
        return Response(
            OrderSerializer(order).data,
            status=status.HTTP_201_CREATED
        )

class OrderDetailView(generics.RetrieveUpdateAPIView):
    """
    Retrieve or update a specific order.
    """
    permission_classes = [IsAuthenticated]
    serializer_class = OrderSerializer
    
    def get_object(self):
        return get_order_by_id(
            order_id=self.kwargs['pk'],
            user_id=self.request.user.id
        )
```

**What views should NOT contain:**
- Complex business logic
- Database queries (use selectors)
- Email sending or external API calls
- Complex data transformations

## Step 4: Smart Serializers

Serializers handle data validation and transformation:

```python
# apps/orders/api/v1/serializers.py
from rest_framework import serializers
from ...models import Order

class OrderItemCreateSerializer(serializers.Serializer):
    """Serializer for creating order items."""
    product_id = serializers.IntegerField(min_value=1)
    quantity = serializers.IntegerField(min_value=1, max_value=100)

class OrderCreateSerializer(serializers.Serializer):
    """Serializer for creating orders."""
    items = OrderItemCreateSerializer(many=True, min_length=1)
    
    def validate_items(self, value):
        """Ensure no duplicate products in the order."""
        product_ids = [item['product_id'] for item in value]
        if len(product_ids) != len(set(product_ids)):
            raise serializers.ValidationError("Duplicate products not allowed")
        return value

class OrderItemSerializer(serializers.Serializer):
    """Serializer for order items in responses."""
    product_id = serializers.IntegerField()
    product_name = serializers.CharField(source='product.name')
    quantity = serializers.IntegerField()
    unit_price = serializers.DecimalField(max_digits=10, decimal_places=2)

class OrderSerializer(serializers.ModelSerializer):
    """Serializer for order responses."""
    items = OrderItemSerializer(many=True, read_only=True)
    user_name = serializers.CharField(source='user.get_full_name', read_only=True)
    
    class Meta:
        model = Order
        fields = [
            'id', 'user_name', 'total_amount', 'status', 
            'created_at', 'updated_at', 'items'
        ]
        read_only_fields = ['id', 'created_at', 'updated_at']
```

## Step 5: Organising URLs

Keep URLs organised by version and domain:

```python
# apps/orders/api/v1/urls.py
from django.urls import path
from .views import OrderListCreateView, OrderDetailView

urlpatterns = [
    path('', OrderListCreateView.as_view(), name='order-list-create'),
    path('<int:pk>/', OrderDetailView.as_view(), name='order-detail'),
]
```

```python
# apps/orders/api/urls.py
from django.urls import path, include

urlpatterns = [
    path('v1/', include('apps.orders.api.v1.urls')),
    # path('v2/', include('apps.orders.api.v2.urls')),  # Future versions
]
```

```python
# config/urls.py
from django.contrib import admin
from django.urls import path, include

urlpatterns = [
    path('admin/', admin.site.urls),
    path('api/orders/', include('apps.orders.api.urls')),
    path('api/users/', include('apps.users.api.urls')),
]
```

## Step 6: Common Utilities

Keep reusable code in the `common` directory:

```python
# common/exceptions.py
from rest_framework.views import exception_handler
from rest_framework.response import Response

def custom_exception_handler(exc, context):
    """Custom exception handler for consistent error responses."""
    response = exception_handler(exc, context)
    
    if response is not None:
        custom_response_data = {
            'error': True,
            'message': 'An error occurred',
            'details': response.data
        }
        response.data = custom_response_data
    
    return response
```

```python
# common/permissions.py
from rest_framework import permissions

class IsOwnerOrReadOnly(permissions.BasePermission):
    """
    Custom permission to only allow owners of an object to edit it.
    """
    def has_object_permission(self, request, view, obj):
        # Read permissions are allowed for any request
        if request.method in permissions.SAFE_METHODS:
            return True
        
        # Write permissions only for the owner
        return obj.user == request.user
```

## Step 7: Testing Structure

Keep tests organised and focused:

```python
# tests/test_orders/test_services.py
import pytest
from apps.orders.services import create_order, InsufficientStock
from tests.factories import UserFactory

@pytest.mark.django_db
class TestCreateOrder:
    def test_create_order_success(self):
        user = UserFactory()
        items = [
            {'product_id': 1, 'quantity': 2},
            {'product_id': 2, 'quantity': 1}
        ]
        
        order = create_order(user_id=user.id, items=items)
        
        assert order.user == user
        assert order.status == 'pending'
        assert order.items.count() == 2
    
    def test_create_order_insufficient_stock(self):
        user = UserFactory()
        items = [{'product_id': 999, 'quantity': 100}]  # Non-existent product
        
        with pytest.raises(InsufficientStock):
            create_order(user_id=user.id, items=items)
```

## Benefits of This Structure

### 1. **Scalability**
- Easy to add new features without touching existing code
- Team members can work on different domains without conflicts
- Clear boundaries between components

### 2. **Testability**
- Each layer can be tested independently
- Services contain pure business logic (easy to test)
- Views only test HTTP concerns

### 3. **Maintainability**
- Related code is grouped together
- Single responsibility principle enforced
- Easy to find and fix bugs

### 4. **Reusability**
- Services can be reused across multiple views
- Selectors prevent duplicated queries
- Common utilities shared across apps

## Migration Guide

If you have an existing project, migrate gradually:

### Step 1: Start with new features
Use this structure for all new code.

### Step 2: Extract services
Move business logic from views to services.

### Step 3: Create selectors
Move complex queries from views to selectors.

### Step 4: Reorganise gradually
Move files to the new structure during regular maintenance.

## Common Mistakes to Avoid

### ❌ Fat Models
```python
# DON'T put business logic in models
class Order(models.Model):
    def send_confirmation_email(self):  # ❌ This belongs in a service
        pass
    
    def calculate_tax(self):  # ❌ This belongs in a service
        pass
```

### ❌ Fat Views
```python
# DON'T put business logic in views
class OrderCreateView(APIView):
    def post(self, request):
        # ❌ 100 lines of business logic here
        pass
```

### ❌ Circular Imports
```python
# apps/orders/services.py
from apps.users.services import send_notification  # ❌ Can cause circular imports

# Better: Use events or separate shared services
```

## Pro Tips 💡

1. **Start simple**: Don't over-engineer small projects
2. **Extract gradually**: Move logic to services when views get fat
3. **Keep domains separate**: Orders shouldn't directly import User services
4. **Use dependency injection**: Pass services to views for better testing
5. **Document your patterns**: Make sure the team understands the structure

---

**Next Recipe:** [API Responses →](03-api-responses.md)