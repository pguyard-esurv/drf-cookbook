# Django REST Framework Best Practices

## Table of Contents
1. [Project Structure](#project-structure)
2. [Models](#models)
3. [Serializers](#serializers)
4. [Views and ViewSets](#views-and-viewsets)
5. [URLs and Routing](#urls-and-routing)
6. [Authentication and Permissions](#authentication-and-permissions)
7. [Filtering, Searching, and Pagination](#filtering-searching-and-pagination)
8. [Error Handling](#error-handling)
9. [Testing](#testing)
10. [Performance Optimisation](#performance-optimisation)
11. [Security Considerations](#security-considerations)
12. [Common Pitfalls and Anti-patterns](#common-pitfalls-and-anti-patterns)

## Project Structure

### Best Practice: Organise apps by domain/feature
```
project/
├── apps/
│   ├── users/
│   │   ├── models.py
│   │   ├── serializers.py
│   │   ├── views.py
│   │   ├── urls.py
│   │   └── tests/
│   ├── products/
│   │   ├── models.py
│   │   ├── serializers.py
│   │   ├── views.py
│   │   ├── urls.py
│   │   └── tests/
│   └── orders/
├── config/
│   ├── settings/
│   ├── urls.py
│   └── wsgi.py
└── requirements/
```

## Models

### Best Practice: Use proper field types and constraints
```python
from django.db import models
from django.core.validators import MinValueValidator, MaxValueValidator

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
    created_at = models.DateTimeField(auto_now_add=True)
    updated_at = models.DateTimeField(auto_now=True)
    is_active = models.BooleanField(default=True, db_index=True)
    
    class Meta:
        ordering = ['-created_at']
        indexes = [
            models.Index(fields=['category', '-created_at']),
        ]
    
    def __str__(self):
        return self.name
```

### Best Practice: Use model managers for common queries
```python
class ActiveProductManager(models.Manager):
    def get_queryset(self):
        return super().get_queryset().filter(is_active=True)

class Product(models.Model):
    # ... fields ...
    
    objects = models.Manager()  # Default manager
    active = ActiveProductManager()  # Custom manager
```

## Serializers

### Best Practice: Use separate serializers for different contexts
```python
from rest_framework import serializers
from .models import Product

class ProductListSerializer(serializers.ModelSerializer):
    """Lightweight serializer for list views"""
    class Meta:
        model = Product
        fields = ['id', 'name', 'price', 'category']

class ProductDetailSerializer(serializers.ModelSerializer):
    """Full serializer for detail views"""
    category_name = serializers.CharField(source='category.name', read_only=True)
    
    class Meta:
        model = Product
        fields = ['id', 'name', 'price', 'category', 'category_name', 
                 'description', 'created_at', 'updated_at']

class ProductCreateSerializer(serializers.ModelSerializer):
    """Serializer for creating products"""
    class Meta:
        model = Product
        fields = ['name', 'price', 'category', 'description']
    
    def validate_price(self, value):
        if value <= 0:
            raise serializers.ValidationError("Price must be positive")
        return value
```

### Best Practice: Use SerializerMethodField for computed values
```python
class ProductSerializer(serializers.ModelSerializer):
    discounted_price = serializers.SerializerMethodField()
    is_on_sale = serializers.SerializerMethodField()
    
    class Meta:
        model = Product
        fields = ['id', 'name', 'price', 'discounted_price', 'is_on_sale']
    
    def get_discounted_price(self, obj):
        # Apply business logic for discounts
        discount = getattr(obj, 'discount', 0)
        return obj.price * (1 - discount / 100)
    
    def get_is_on_sale(self, obj):
        return hasattr(obj, 'discount') and obj.discount > 0
```

### Best Practice: Handle nested relationships properly
```python
class CategorySerializer(serializers.ModelSerializer):
    class Meta:
        model = Category
        fields = ['id', 'name']

class ProductWithCategorySerializer(serializers.ModelSerializer):
    category = CategorySerializer(read_only=True)
    category_id = serializers.IntegerField(write_only=True)
    
    class Meta:
        model = Product
        fields = ['id', 'name', 'price', 'category', 'category_id']
```

## Views and ViewSets

### Best Practice: Use ViewSets for CRUD operations
```python
from rest_framework import viewsets, status
from rest_framework.decorators import action
from rest_framework.response import Response
from django_filters.rest_framework import DjangoFilterBackend

class ProductViewSet(viewsets.ModelViewSet):
    queryset = Product.active.all()
    filter_backends = [DjangoFilterBackend]
    filterset_fields = ['category', 'price']
    
    def get_serializer_class(self):
        if self.action == 'list':
            return ProductListSerializer
        elif self.action == 'create':
            return ProductCreateSerializer
        return ProductDetailSerializer
    
    def get_queryset(self):
        queryset = super().get_queryset()
        if self.action == 'list':
            return queryset.select_related('category')
        return queryset
    
    @action(detail=True, methods=['post'])
    def set_featured(self, request, pk=None):
        product = self.get_object()
        product.is_featured = True
        product.save()
        return Response({'status': 'featured set'})
    
    @action(detail=False)
    def featured(self, request):
        featured_products = self.get_queryset().filter(is_featured=True)
        serializer = self.get_serializer(featured_products, many=True)
        return Response(serializer.data)
```

### Best Practice: Use function-based views for simple endpoints
```python
from rest_framework.decorators import api_view, permission_classes
from rest_framework.permissions import IsAuthenticated

@api_view(['GET'])
@permission_classes([IsAuthenticated])
def user_dashboard(request):
    user = request.user
    data = {
        'recent_orders': user.orders.filter(
            created_at__gte=timezone.now() - timedelta(days=30)
        ).count(),
        'total_spent': user.orders.aggregate(
            total=models.Sum('total_amount')
        )['total'] or 0
    }
    return Response(data)
```

## URLs and Routing

### Best Practice: Use DRF routers for ViewSets
```python
# urls.py
from django.urls import path, include
from rest_framework.routers import DefaultRouter
from .views import ProductViewSet, user_dashboard

router = DefaultRouter()
router.register(r'products', ProductViewSet)

urlpatterns = [
    path('api/', include(router.urls)),
    path('api/dashboard/', user_dashboard, name='user-dashboard'),
]
```

### Best Practice: Version your APIs
```python
# config/urls.py
from django.urls import path, include

urlpatterns = [
    path('api/v1/', include('apps.products.urls')),
    path('api/v2/', include('apps.products.v2_urls')),
]
```

## Authentication and Permissions

### Best Practice: Use token-based authentication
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

### Best Practice: Create custom permissions
```python
from rest_framework import permissions

class IsOwnerOrReadOnly(permissions.BasePermission):
    def has_object_permission(self, request, view, obj):
        # Read permissions for any request
        if request.method in permissions.SAFE_METHODS:
            return True
        
        # Write permissions only to the owner
        return obj.owner == request.user

class IsAuthorOrReadOnly(permissions.BasePermission):
    def has_permission(self, request, view):
        if request.method in permissions.SAFE_METHODS:
            return True
        return request.user.is_authenticated
    
    def has_object_permission(self, request, view, obj):
        if request.method in permissions.SAFE_METHODS:
            return True
        return obj.author == request.user
```

### Best Practice: Use permission classes in views
```python
class ProductViewSet(viewsets.ModelViewSet):
    permission_classes = [IsAuthenticated, IsOwnerOrReadOnly]
    
    def perform_create(self, serializer):
        serializer.save(owner=self.request.user)
```

## Filtering, Searching, and Pagination

### Best Practice: Use django-filter for complex filtering
```python
import django_filters
from django_filters.rest_framework import DjangoFilterBackend

class ProductFilter(django_filters.FilterSet):
    min_price = django_filters.NumberFilter(field_name="price", lookup_expr='gte')
    max_price = django_filters.NumberFilter(field_name="price", lookup_expr='lte')
    category = django_filters.CharFilter(field_name="category__name", lookup_expr='icontains')
    
    class Meta:
        model = Product
        fields = ['min_price', 'max_price', 'category']

class ProductViewSet(viewsets.ModelViewSet):
    filter_backends = [DjangoFilterBackend]
    filterset_class = ProductFilter
```

### Best Practice: Configure pagination
```python
# settings.py
REST_FRAMEWORK = {
    'DEFAULT_PAGINATION_CLASS': 'rest_framework.pagination.PageNumberPagination',
    'PAGE_SIZE': 20,
}

# Custom pagination
from rest_framework.pagination import PageNumberPagination

class StandardResultsSetPagination(PageNumberPagination):
    page_size = 20
    page_size_query_param = 'page_size'
    max_page_size = 100
```

## Error Handling

### Best Practice: Create custom exception handlers
```python
from rest_framework.views import exception_handler
from rest_framework.response import Response
import logging

logger = logging.getLogger(__name__)

def custom_exception_handler(exc, context):
    response = exception_handler(exc, context)
    
    if response is not None:
        logger.error(f"API Error: {exc}")
        
        custom_response_data = {
            'error': {
                'status_code': response.status_code,
                'message': 'An error occurred',
                'details': response.data
            }
        }
        response.data = custom_response_data
    
    return response
```

### Best Practice: Use proper HTTP status codes
```python
from rest_framework import status

class ProductViewSet(viewsets.ModelViewSet):
    def create(self, request, *args, **kwargs):
        serializer = self.get_serializer(data=request.data)
        if serializer.is_valid():
            self.perform_create(serializer)
            return Response(serializer.data, status=status.HTTP_201_CREATED)
        return Response(serializer.errors, status=status.HTTP_400_BAD_REQUEST)
    
    def destroy(self, request, *args, **kwargs):
        instance = self.get_object()
        if instance.orders.exists():
            return Response(
                {'error': 'Cannot delete product with existing orders'}, 
                status=status.HTTP_409_CONFLICT
            )
        self.perform_destroy(instance)
        return Response(status=status.HTTP_204_NO_CONTENT)
```

## Testing

### Best Practice: Use APITestCase for testing
```python
from rest_framework.test import APITestCase
from rest_framework import status
from django.contrib.auth.models import User
from .models import Product, Category

class ProductAPITestCase(APITestCase):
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
        url = '/api/products/'
        response = self.client.get(url)
        self.assertEqual(response.status_code, status.HTTP_200_OK)
        self.assertEqual(len(response.data['results']), 1)
    
    def test_create_product_authenticated(self):
        self.client.force_authenticate(user=self.user)
        url = '/api/products/'
        data = {
            'name': 'New Product',
            'price': 149.99,
            'category': self.category.id
        }
        response = self.client.post(url, data)
        self.assertEqual(response.status_code, status.HTTP_201_CREATED)
        self.assertEqual(Product.objects.count(), 2)
    
    def test_create_product_unauthenticated(self):
        url = '/api/products/'
        data = {'name': 'New Product', 'price': 149.99}
        response = self.client.post(url, data)
        self.assertEqual(response.status_code, status.HTTP_401_UNAUTHORIZED)
```

### Best Practice: Use factories for test data
```python
import factory
from factory.django import DjangoModelFactory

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
    owner = factory.SubFactory('apps.users.factories.UserFactory')

# Usage in tests
def test_product_creation(self):
    product = ProductFactory()
    self.assertTrue(isinstance(product, Product))
```

## Performance Optimisation

### Best Practice: Use select_related and prefetch_related
```python
class ProductViewSet(viewsets.ModelViewSet):
    def get_queryset(self):
        queryset = Product.objects.all()
        
        if self.action == 'list':
            return queryset.select_related('category').prefetch_related('tags')
        elif self.action == 'retrieve':
            return queryset.select_related('category', 'owner').prefetch_related(
                'reviews__user', 'tags'
            )
        return queryset
```

### Best Practice: Use database indexes
```python
class Product(models.Model):
    name = models.CharField(max_length=255, db_index=True)
    category = models.ForeignKey(Category, on_delete=models.CASCADE)
    created_at = models.DateTimeField(auto_now_add=True)
    
    class Meta:
        indexes = [
            models.Index(fields=['category', '-created_at']),
            models.Index(fields=['name', 'category']),
        ]
```

### Best Practice: Cache expensive operations
```python
from django.core.cache import cache
from django.utils.decorators import method_decorator
from django.views.decorators.cache import cache_page

class ProductViewSet(viewsets.ModelViewSet):
    @method_decorator(cache_page(60 * 15))  # Cache for 15 minutes
    def list(self, request, *args, **kwargs):
        return super().list(request, *args, **kwargs)
    
    @action(detail=False)
    def featured(self, request):
        cache_key = 'featured_products'
        featured = cache.get(cache_key)
        
        if featured is None:
            featured = list(self.get_queryset().filter(is_featured=True))
            cache.set(cache_key, featured, 60 * 30)  # Cache for 30 minutes
        
        serializer = self.get_serializer(featured, many=True)
        return Response(serializer.data)
```

## Security Considerations

### Best Practice: Validate input data
```python
class ProductCreateSerializer(serializers.ModelSerializer):
    class Meta:
        model = Product
        fields = ['name', 'price', 'description']
    
    def validate_name(self, value):
        if len(value.strip()) < 3:
            raise serializers.ValidationError("Name must be at least 3 characters")
        return value.strip()
    
    def validate_price(self, value):
        if value <= 0:
            raise serializers.ValidationError("Price must be positive")
        if value > 10000:
            raise serializers.ValidationError("Price cannot exceed $10,000")
        return value
```

### Best Practice: Use HTTPS and secure headers
```python
# settings.py
SECURE_SSL_REDIRECT = True
SECURE_HSTS_SECONDS = 31536000
SECURE_HSTS_INCLUDE_SUBDOMAINS = True
SECURE_HSTS_PRELOAD = True
SECURE_CONTENT_TYPE_NOSNIFF = True
SECURE_BROWSER_XSS_FILTER = True

# CORS settings
CORS_ALLOW_CREDENTIALS = True
CORS_ALLOWED_ORIGINS = [
    "https://yourdomain.com",
]
```

### Best Practice: Rate limiting
```python
# Using django-ratelimit
from django_ratelimit.decorators import ratelimit

@ratelimit(key='ip', rate='10/m', method='POST')
@api_view(['POST'])
def create_product(request):
    # Your view logic here
    pass
```

## Common Pitfalls and Anti-patterns

### ❌ Don't expose all model fields
```python
# BAD
class UserSerializer(serializers.ModelSerializer):
    class Meta:
        model = User
        fields = '__all__'  # Exposes password, email, etc.
```

```python
# GOOD
class UserSerializer(serializers.ModelSerializer):
    class Meta:
        model = User
        fields = ['id', 'username', 'first_name', 'last_name']
```

### ❌ Don't use a single serializer for everything
```python
# BAD - One serializer doing everything
class ProductSerializer(serializers.ModelSerializer):
    class Meta:
        model = Product
        fields = '__all__'
```

```python
# GOOD - Separate serializers for different contexts
class ProductListSerializer(serializers.ModelSerializer):
    class Meta:
        model = Product
        fields = ['id', 'name', 'price']

class ProductDetailSerializer(serializers.ModelSerializer):
    class Meta:
        model = Product
        fields = '__all__'
```

### ❌ Don't forget to optimize queries
```python
# BAD - N+1 query problem
def get_products_with_categories(request):
    products = Product.objects.all()
    for product in products:
        print(product.category.name)  # Hits database for each product
```

```python
# GOOD
def get_products_with_categories(request):
    products = Product.objects.select_related('category').all()
    for product in products:
        print(product.category.name)  # No additional queries
```

### ❌ Don't ignore error handling
```python
# BAD
def create_product(request):
    serializer = ProductSerializer(data=request.data)
    serializer.save()  # Could raise ValidationError
    return Response(serializer.data)
```

```python
# GOOD
def create_product(request):
    serializer = ProductSerializer(data=request.data)
    if serializer.is_valid():
        serializer.save()
        return Response(serializer.data, status=status.HTTP_201_CREATED)
    return Response(serializer.errors, status=status.HTTP_400_BAD_REQUEST)
```

### ❌ Don't hardcode URLs
```python
# BAD
return Response({'detail_url': '/api/products/1/'})
```

```python
# GOOD
from django.urls import reverse
return Response({
    'detail_url': reverse('product-detail', kwargs={'pk': product.pk})
})
```

### ❌ Don't bypass DRF's built-in features
```python
# BAD - Manual pagination
def product_list(request):
    page = int(request.GET.get('page', 1))
    products = Product.objects.all()[(page-1)*10:page*10]
    # ... manual pagination logic
```

```python
# GOOD - Use DRF's pagination
class ProductViewSet(viewsets.ModelViewSet):
    queryset = Product.objects.all()
    pagination_class = StandardResultsSetPagination
```

## Configuration Best Practices

### Environment-based settings
```python
# settings/base.py
import os
from pathlib import Path

BASE_DIR = Path(__file__).resolve().parent.parent.parent

REST_FRAMEWORK = {
    'DEFAULT_RENDERER_CLASSES': [
        'rest_framework.renderers.JSONRenderer',
    ],
    'DEFAULT_PERMISSION_CLASSES': [
        'rest_framework.permissions.IsAuthenticated',
    ],
    'DEFAULT_AUTHENTICATION_CLASSES': [
        'rest_framework.authentication.TokenAuthentication',
    ],
    'DEFAULT_FILTER_BACKENDS': [
        'django_filters.rest_framework.DjangoFilterBackend',
        'rest_framework.filters.SearchFilter',
        'rest_framework.filters.OrderingFilter',
    ],
    'DEFAULT_PAGINATION_CLASS': 'rest_framework.pagination.PageNumberPagination',
    'PAGE_SIZE': 20,
    'DEFAULT_THROTTLE_CLASSES': [
        'rest_framework.throttling.AnonRateThrottle',
        'rest_framework.throttling.UserRateThrottle',
    ],
    'DEFAULT_THROTTLE_RATES': {
        'anon': '100/day',
        'user': '1000/day',
    }
}

# settings/production.py
from .base import *

DEBUG = False
REST_FRAMEWORK['DEFAULT_RENDERER_CLASSES'] = [
    'rest_framework.renderers.JSONRenderer',
]
```

This comprehensive guide covers the essential best practices for Django REST Framework development with concrete examples that your team can implement immediately.