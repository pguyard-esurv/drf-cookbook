# Django REST Framework Best Practices Guide
## A practical guide for building maintainable APIs

### Table of Contents
1. [Golden Principles](#golden-principles)
2. [Project Structure](#project-structure)
3. [Models - The Foundation](#models-the-foundation)
4. [Serializers - Data Validation](#serializers-data-validation)
5. [Views - Keep Them Simple](#views-keep-them-simple)
6. [Services - Business Logic](#services-business-logic)
7. [URLs and Routing](#urls-and-routing)
8. [Authentication and Permissions](#authentication-and-permissions)
9. [Error Handling](#error-handling)
10. [Query Optimisation](#query-optimisation)
11. [Pagination and Filtering](#pagination-and-filtering)
12. [Testing Your API](#testing-your-api)
13. [Security Basics](#security-basics)
14. [Common Mistakes to Avoid](#common-mistakes-to-avoid)

---

## Golden Principles

Before diving into code, remember these core principles:

- **Keep views thin**: Views should only handle HTTP requests and responses
- **Put business logic in services**: Create separate service files for complex operations
- **Validate everything**: Never trust incoming data
- **Be explicit**: Avoid shortcuts like `fields = '__all__'`
- **Fail gracefully**: Return meaningful error messages
- **Optimise queries early**: Use `select_related` and `prefetch_related`

---

## Project Structure

Organise your Django project by feature, not by file type:

```
myproject/
├── config/
│   ├── settings/
│   │   ├── base.py
│   │   ├── local.py
│   │   └── production.py
│   └── urls.py
├── apps/
│   ├── users/
│   │   ├── models.py
│   │   ├── serializers.py
│   │   ├── views.py
│   │   ├── services.py      # Business logic here
│   │   ├── urls.py
│   │   └── tests/
│   └── products/
│       ├── models.py
│       ├── serializers.py
│       ├── views.py
│       ├── services.py
│       ├── urls.py
│       └── tests/
└── common/
    ├── permissions.py
    ├── pagination.py
    └── exceptions.py
```

**Why this structure?**
- Each app focuses on one business domain
- Related files are grouped together
- Easy to find and modify features
- Services separate business logic from HTTP handling

---

## Models - The Foundation

### Write Clear, Explicit Models

```python
# Good: Clear field definitions with constraints
class Product(models.Model):
    name = models.CharField(max_length=255, db_index=True)
    price = models.DecimalField(
        max_digits=10, 
        decimal_places=2,
        validators=[MinValueValidator(0.01)]
    )
    category = models.ForeignKey(
        'Category',
        on_delete=models.PROTECT,  # Prevent accidental deletion
        related_name='products'
    )
    is_active = models.BooleanField(default=True, db_index=True)
    created_at = models.DateTimeField(auto_now_add=True)
    updated_at = models.DateTimeField(auto_now=True)
    
    class Meta:
        ordering = ['-created_at']
        indexes = [
            models.Index(fields=['category', '-created_at']),
        ]
    
    def __str__(self):
        return self.name
```

### Use Model Managers for Common Queries

```python
class ActiveProductManager(models.Manager):
    def get_queryset(self):
        return super().get_queryset().filter(is_active=True)

class Product(models.Model):
    # ... fields ...
    
    objects = models.Manager()  # Default manager
    active = ActiveProductManager()  # Custom manager

# Usage:
# Product.objects.all()  # All products
# Product.active.all()   # Only active products
```

---

## Serializers - Data Validation

### Create Different Serializers for Different Purposes

Don't use one serializer for everything. Create specific serializers for different contexts:

```python
from rest_framework import serializers

# For listing products (minimal data)
class ProductListSerializer(serializers.ModelSerializer):
    category_name = serializers.CharField(source='category.name', read_only=True)
    
    class Meta:
        model = Product
        fields = ['id', 'name', 'price', 'category_name']

# For product details (full data)
class ProductDetailSerializer(serializers.ModelSerializer):
    category = serializers.StringRelatedField()
    
    class Meta:
        model = Product
        fields = ['id', 'name', 'price', 'category', 'description', 
                 'created_at', 'updated_at']

# For creating products (validation focused)
class ProductCreateSerializer(serializers.ModelSerializer):
    class Meta:
        model = Product
        fields = ['name', 'price', 'category', 'description']
    
    def validate_price(self, value):
        if value <= 0:
            raise serializers.ValidationError("Price must be positive")
        return value
    
    def validate_name(self, value):
        if len(value.strip()) < 3:
            raise serializers.ValidationError("Name must be at least 3 characters")
        return value.strip()
```

### Handle Nested Relationships Properly

```python
class OrderSerializer(serializers.ModelSerializer):
    # Read: Show full customer info
    customer = CustomerSerializer(read_only=True)
    # Write: Accept just the ID
    customer_id = serializers.IntegerField(write_only=True)
    
    class Meta:
        model = Order
        fields = ['id', 'customer', 'customer_id', 'total', 'created_at']
```

---

## Views - Keep Them Simple

Views should be thin - they handle HTTP requests and delegate business logic to services.

### Use ViewSets for Standard CRUD Operations

```python
from rest_framework import viewsets, status
from rest_framework.decorators import action
from rest_framework.response import Response

class ProductViewSet(viewsets.ModelViewSet):
    queryset = Product.objects.all()
    
    def get_serializer_class(self):
        if self.action == 'list':
            return ProductListSerializer
        elif self.action == 'create':
            return ProductCreateSerializer
        return ProductDetailSerializer
    
    def get_queryset(self):
        # Optimise queries based on action
        queryset = super().get_queryset()
        if self.action == 'list':
            return queryset.select_related('category')
        return queryset
    
    # Custom action example
    @action(detail=True, methods=['post'])
    def mark_featured(self, request, pk=None):
        product = self.get_object()
        product.is_featured = True
        product.save()
        return Response({'status': 'product marked as featured'})
```

### Use Function-Based Views for Simple Operations

```python
from rest_framework.decorators import api_view, permission_classes
from rest_framework.permissions import IsAuthenticated

@api_view(['GET'])
@permission_classes([IsAuthenticated])
def user_stats(request):
    user = request.user
    stats = {
        'orders_count': user.orders.count(),
        'total_spent': user.orders.aggregate(
            total=models.Sum('total_amount')
        )['total'] or 0
    }
    return Response(stats)
```

---

## Services - Business Logic

Keep business logic separate from views by creating service functions:

```python
# products/services.py
from django.db import transaction
from .models import Product, Category

class ProductNotFound(Exception):
    pass

class InsufficientStock(Exception):
    pass

@transaction.atomic
def create_product(name, price, category_id, description=None):
    """Create a new product with validation"""
    try:
        category = Category.objects.get(id=category_id)
    except Category.DoesNotExist:
        raise ValueError("Category does not exist")
    
    product = Product.objects.create(
        name=name,
        price=price,
        category=category,
        description=description
    )
    return product

@transaction.atomic
def update_product_stock(product_id, quantity_change):
    """Update product stock with proper locking"""
    try:
        product = Product.objects.select_for_update().get(id=product_id)
    except Product.DoesNotExist:
        raise ProductNotFound(f"Product {product_id} not found")
    
    new_stock = product.stock + quantity_change
    if new_stock < 0:
        raise InsufficientStock(f"Not enough stock. Available: {product.stock}")
    
    product.stock = new_stock
    product.save()
    return product
```

### Use Services in Views

```python
# products/views.py
from rest_framework import status
from rest_framework.response import Response
from . import services

class ProductViewSet(viewsets.ModelViewSet):
    def create(self, request):
        serializer = ProductCreateSerializer(data=request.data)
        serializer.is_valid(raise_exception=True)
        
        try:
            product = services.create_product(**serializer.validated_data)
        except ValueError as e:
            return Response(
                {'error': str(e)}, 
                status=status.HTTP_400_BAD_REQUEST
            )
        
        response_serializer = ProductDetailSerializer(product)
        return Response(response_serializer.data, status=status.HTTP_201_CREATED)
```

---

## URLs and Routing

### Use DRF Routers for ViewSets

```python
# products/urls.py
from django.urls import path, include
from rest_framework.routers import DefaultRouter
from . import views

router = DefaultRouter()
router.register(r'products', views.ProductViewSet)
router.register(r'categories', views.CategoryViewSet)

urlpatterns = [
    path('', include(router.urls)),
    path('stats/', views.user_stats, name='user-stats'),
]

# Main urls.py
urlpatterns = [
    path('admin/', admin.site.urls),
    path('api/v1/', include('products.urls')),
]
```

---

## Authentication and Permissions

### Basic Authentication Setup

```python
# settings.py
REST_FRAMEWORK = {
    'DEFAULT_AUTHENTICATION_CLASSES': [
        'rest_framework.authentication.TokenAuthentication',
        'rest_framework.authentication.SessionAuthentication',
    ],
    'DEFAULT_PERMISSION_CLASSES': [
        'rest_framework.permissions.IsAuthenticated',
    ],
}
```

### Create Custom Permissions

```python
# common/permissions.py
from rest_framework import permissions

class IsOwnerOrReadOnly(permissions.BasePermission):
    """
    Custom permission to only allow owners to edit their objects.
    """
    def has_object_permission(self, request, view, obj):
        # Read permissions for any request
        if request.method in permissions.SAFE_METHODS:
            return True
        
        # Write permissions only for the owner
        return obj.owner == request.user

# Usage in views
class ProductViewSet(viewsets.ModelViewSet):
    permission_classes = [IsAuthenticated, IsOwnerOrReadOnly]
    
    def perform_create(self, serializer):
        serializer.save(owner=self.request.user)
```

---

## Error Handling

### Standard Error Response Format

Create consistent error responses:

```python
# common/exceptions.py
from rest_framework.views import exception_handler
from rest_framework.response import Response

def custom_exception_handler(exc, context):
    response = exception_handler(exc, context)
    
    if response is not None:
        custom_response_data = {
            'error': {
                'message': 'An error occurred',
                'details': response.data,
                'status_code': response.status_code
            }
        }
        response.data = custom_response_data
    
    return response

# settings.py
REST_FRAMEWORK = {
    'EXCEPTION_HANDLER': 'common.exceptions.custom_exception_handler',
}
```

### Handle Errors in Views

```python
from rest_framework import status

def create_product(request):
    try:
        # Your logic here
        pass
    except ValidationError as e:
        return Response(
            {'error': {'message': 'Validation failed', 'details': str(e)}},
            status=status.HTTP_400_BAD_REQUEST
        )
    except Product.DoesNotExist:
        return Response(
            {'error': {'message': 'Product not found'}},
            status=status.HTTP_404_NOT_FOUND
        )
```

---

## Query Optimisation

### Always Use select_related and prefetch_related

```python
# Bad: This will cause N+1 queries
def get_products():
    products = Product.objects.all()
    for product in products:
        print(product.category.name)  # Database hit for each product!

# Good: Optimise with select_related
def get_products():
    products = Product.objects.select_related('category').all()
    for product in products:
        print(product.category.name)  # No additional queries

# For many-to-many or reverse foreign keys, use prefetch_related
def get_categories_with_products():
    categories = Category.objects.prefetch_related('products').all()
    for category in categories:
        for product in category.products.all():  # No additional queries
            print(product.name)
```

### Create Selector Functions

```python
# products/selectors.py
from django.db.models import Prefetch

def get_products_with_categories():
    """Get all products with their categories optimised"""
    return Product.objects.select_related('category').filter(is_active=True)

def get_product_detail(product_id):
    """Get a single product with all related data"""
    return Product.objects.select_related('category', 'owner').prefetch_related(
        'reviews__user',
        'tags'
    ).get(id=product_id)

# Use in views
class ProductViewSet(viewsets.ModelViewSet):
    def get_queryset(self):
        if self.action == 'list':
            return selectors.get_products_with_categories()
        return Product.objects.all()
    
    def retrieve(self, request, pk=None):
        product = selectors.get_product_detail(pk)
        serializer = self.get_serializer(product)
        return Response(serializer.data)
```

---

## Pagination and Filtering

### Set Up Pagination

```python
# settings.py
REST_FRAMEWORK = {
    'DEFAULT_PAGINATION_CLASS': 'rest_framework.pagination.PageNumberPagination',
    'PAGE_SIZE': 20,
}

# Custom pagination
from rest_framework.pagination import PageNumberPagination

class StandardPagination(PageNumberPagination):
    page_size = 20
    page_size_query_param = 'page_size'
    max_page_size = 100
```

### Add Filtering with django-filter

```python
# Install: pip install django-filter

# products/filters.py
import django_filters

class ProductFilter(django_filters.FilterSet):
    name = django_filters.CharFilter(lookup_expr='icontains')
    min_price = django_filters.NumberFilter(field_name="price", lookup_expr='gte')
    max_price = django_filters.NumberFilter(field_name="price", lookup_expr='lte')
    category = django_filters.CharFilter(field_name="category__name", lookup_expr='icontains')
    
    class Meta:
        model = Product
        fields = ['name', 'min_price', 'max_price', 'category']

# In views
from django_filters.rest_framework import DjangoFilterBackend

class ProductViewSet(viewsets.ModelViewSet):
    filter_backends = [DjangoFilterBackend]
    filterset_class = ProductFilter
    
# Usage: /api/products/?name=laptop&min_price=100&max_price=500
```

---

## Testing Your API

### Basic API Testing

```python
# tests/test_products.py
from rest_framework.test import APITestCase
from rest_framework import status
from django.contrib.auth.models import User
from products.models import Product, Category

class ProductAPITest(APITestCase):
    def setUp(self):
        self.user = User.objects.create_user(
            username='testuser',
            password='testpass123'
        )
        self.category = Category.objects.create(name='Electronics')
        self.product = Product.objects.create(
            name='Test Product',
            price=99.99,
            category=self.category,
            owner=self.user
        )
    
    def test_get_product_list(self):
        """Test retrieving product list"""
        url = '/api/v1/products/'
        response = self.client.get(url)
        
        self.assertEqual(response.status_code, status.HTTP_200_OK)
        self.assertEqual(len(response.data['results']), 1)
        self.assertEqual(response.data['results'][0]['name'], 'Test Product')
    
    def test_create_product_authenticated(self):
        """Test creating a product when authenticated"""
        self.client.force_authenticate(user=self.user)
        url = '/api/v1/products/'
        data = {
            'name': 'New Product',
            'price': 149.99,
            'category': self.category.id
        }
        response = self.client.post(url, data)
        
        self.assertEqual(response.status_code, status.HTTP_201_CREATED)
        self.assertEqual(Product.objects.count(), 2)
    
    def test_create_product_unauthenticated(self):
        """Test creating a product when not authenticated"""
        url = '/api/v1/products/'
        data = {'name': 'New Product', 'price': 149.99}
        response = self.client.post(url, data)
        
        self.assertEqual(response.status_code, status.HTTP_401_UNAUTHORIZED)
```

### Use Factory Boy for Test Data

```python
# Install: pip install factory-boy

# tests/factories.py
import factory
from factory.django import DjangoModelFactory
from django.contrib.auth.models import User
from products.models import Product, Category

class UserFactory(DjangoModelFactory):
    class Meta:
        model = User
    
    username = factory.Sequence(lambda n: f"user{n}")
    email = factory.LazyAttribute(lambda obj: f"{obj.username}@example.com")

class CategoryFactory(DjangoModelFactory):
    class Meta:
        model = Category
    
    name = factory.Sequence(lambda n: f"Category {n}")

class ProductFactory(DjangoModelFactory):
    class Meta:
        model = Product
    
    name = factory.Sequence(lambda n: f"Product {n}")
    price = factory.Faker('pydecimal', left_digits=3, right_digits=2, positive=True)
    category = factory.SubFactory(CategoryFactory)
    owner = factory.SubFactory(UserFactory)

# Usage in tests
def test_product_creation(self):
    product = ProductFactory()
    self.assertTrue(isinstance(product, Product))
    self.assertTrue(product.price > 0)
```

---

## Security Basics

### Input Validation

```python
class ProductCreateSerializer(serializers.ModelSerializer):
    class Meta:
        model = Product
        fields = ['name', 'price', 'description']
    
    def validate_name(self, value):
        # Strip whitespace and validate length
        value = value.strip()
        if len(value) < 3:
            raise serializers.ValidationError("Name must be at least 3 characters")
        if len(value) > 255:
            raise serializers.ValidationError("Name is too long")
        return value
    
    def validate_price(self, value):
        if value <= 0:
            raise serializers.ValidationError("Price must be positive")
        if value > 10000:
            raise serializers.ValidationError("Price cannot exceed $10,000")
        return value
```

### Secure Settings

```python
# settings/production.py
DEBUG = False

# Security settings
SECURE_SSL_REDIRECT = True
SECURE_HSTS_SECONDS = 31536000
SECURE_HSTS_INCLUDE_SUBDOMAINS = True
SECURE_CONTENT_TYPE_NOSNIFF = True
SECURE_BROWSER_XSS_FILTER = True

# CORS settings (if using django-cors-headers)
CORS_ALLOW_CREDENTIALS = True
CORS_ALLOWED_ORIGINS = [
    "https://yourdomain.com",
]

# DRF settings
REST_FRAMEWORK = {
    'DEFAULT_RENDERER_CLASSES': [
        'rest_framework.renderers.JSONRenderer',
    ],
    'DEFAULT_PERMISSION_CLASSES': [
        'rest_framework.permissions.IsAuthenticated',
    ],
}
```

---

## Common Mistakes to Avoid

### ❌ DON'T: Expose all model fields

```python
# Bad - exposes everything including sensitive data
class UserSerializer(serializers.ModelSerializer):
    class Meta:
        model = User
        fields = '__all__'  # Dangerous!
```

```python
# Good - explicitly choose fields
class UserSerializer(serializers.ModelSerializer):
    class Meta:
        model = User
        fields = ['id', 'username', 'email', 'first_name', 'last_name']
```

### ❌ DON'T: Put business logic in serializers

```python
# Bad - business logic in serializer
class OrderSerializer(serializers.ModelSerializer):
    def create(self, validated_data):
        order = Order.objects.create(**validated_data)
        # Complex business logic here - WRONG PLACE!
        send_confirmation_email(order)
        update_inventory(order)
        process_payment(order)
        return order
```

```python
# Good - use services for business logic
class OrderSerializer(serializers.ModelSerializer):
    def create(self, validated_data):
        return services.create_order(**validated_data)  # Service handles complexity
```

### ❌ DON'T: Ignore query optimisation

```python
# Bad - N+1 query problem
def get_orders(request):
    orders = Order.objects.all()
    for order in orders:
        print(order.customer.name)  # Database hit for each order!
```

```python
# Good - optimize queries
def get_orders(request):
    orders = Order.objects.select_related('customer').all()
    for order in orders:
        print(order.customer.name)  # No additional queries
```

### ❌ DON'T: Hardcode URLs

```python
# Bad
return Response({'detail_url': '/api/products/1/'})
```

```python
# Good
from django.urls import reverse
return Response({
    'detail_url': reverse('product-detail', kwargs={'pk': product.pk})
})
```

---

## Quick Start Checklist

When starting a new DRF project:

1. **Set up project structure** with apps organised by feature
2. **Configure settings** for different environments (local, production)
3. **Set up authentication** (Token or JWT)
4. **Create models** with proper constraints and indexes
5. **Write separate serializers** for different contexts (list, detail, create)
6. **Keep views thin** and put business logic in services
7. **Add query optimisation** with select_related/prefetch_related
8. **Set up pagination and filtering**
9. **Write tests** for your API endpoints
10. **Add proper error handling**

---

## Additional Resources

- [Django REST Framework Documentation](https://www.django-rest-framework.org/)
- [Django Best Practices](https://django-best-practices.readthedocs.io/)
- [Two Scoops of Django](https://www.feldroy.com/books/two-scoops-of-django-3-x)

Remember: Start simple, follow these patterns, and refactor as your application grows!