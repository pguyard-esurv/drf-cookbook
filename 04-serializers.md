# Recipe 4: Serializers 🔄

> Master data validation and transformation like a pro

## What You'll Learn

By the end of this recipe, you'll know how to:

- ✅ Validate input data properly and securely
- ✅ Transform data between formats (JSON ↔ Python objects)
- ✅ Handle nested relationships efficiently
- ✅ Create custom validation rules
- ✅ Optimise serializers for performance
- ✅ Separate input and output serializers

## The Problem

Many developers treat serializers as just "magic JSON converters" and miss their real power:

```python
# ❌ BAD: One serializer trying to do everything
class UserSerializer(serializers.ModelSerializer):
    class Meta:
        model = User
        fields = '__all__'  # Exposes sensitive data!
        
    def validate(self, attrs):
        # 50 lines of complex validation
        # Mixed concerns everywhere
        return attrs
```

## The Solution: Purpose-Built Serializers

Create **specific serializers** for specific use cases - input validation, output formatting, and nested relationships.

## Step 1: Understanding Serializer Types

### Input Serializers (Validation)
Used for **validating incoming data** (POST/PUT/PATCH requests):

```python
class TaskCreateSerializer(serializers.Serializer):
    """Handles task creation input validation."""
    title = serializers.CharField(max_length=200, min_length=1)
    description = serializers.CharField(allow_blank=True, required=False)
    due_date = serializers.DateTimeField(required=False)
    priority = serializers.ChoiceField(
        choices=['low', 'medium', 'high'], 
        default='medium'
    )
    tags = serializers.ListField(
        child=serializers.CharField(max_length=50),
        required=False,
        max_length=10  # Max 10 tags
    )
```

### Output Serializers (Representation)
Used for **formatting outgoing data** (GET requests):

```python
class TaskSerializer(serializers.Serializer):
    """Handles task output representation."""
    id = serializers.IntegerField()
    title = serializers.CharField()
    description = serializers.CharField()
    completed = serializers.BooleanField()
    created_by = serializers.CharField(source='created_by.username')
    created_at = serializers.DateTimeField()
    updated_at = serializers.DateTimeField()
    
    # Computed fields
    is_overdue = serializers.SerializerMethodField()
    days_until_due = serializers.SerializerMethodField()
    
    def get_is_overdue(self, obj):
        """Check if task is overdue."""
        if not obj.due_date:
            return False
        return obj.due_date < timezone.now() and not obj.completed
    
    def get_days_until_due(self, obj):
        """Calculate days until due date."""
        if not obj.due_date:
            return None
        delta = obj.due_date.date() - timezone.now().date()
        return delta.days
```

### Update Serializers (Partial Updates)
Used for **updating existing objects** (PUT/PATCH requests):

```python
class TaskUpdateSerializer(serializers.Serializer):
    """Handles task updates with different validation rules."""
    title = serializers.CharField(max_length=200, min_length=1, required=False)
    description = serializers.CharField(allow_blank=True, required=False)
    completed = serializers.BooleanField(required=False)
    due_date = serializers.DateTimeField(required=False, allow_null=True)
    priority = serializers.ChoiceField(
        choices=['low', 'medium', 'high'],
        required=False
    )
    
    def validate_due_date(self, value):
        """Custom validation: can't set due date in the past."""
        if value and value < timezone.now():
            raise serializers.ValidationError(
                "Due date cannot be in the past"
            )
        return value
    
    def validate(self, attrs):
        """Cross-field validation."""
        # If marking as completed, clear due date
        if attrs.get('completed') and 'due_date' not in attrs:
            attrs['due_date'] = None
            
        return attrs
```

## Step 2: Advanced Validation Techniques

### Field-Level Validation
Validate individual fields:

```python
class UserRegistrationSerializer(serializers.Serializer):
    username = serializers.CharField(max_length=150)
    email = serializers.EmailField()
    password = serializers.CharField(min_length=8, write_only=True)
    confirm_password = serializers.CharField(write_only=True)
    
    def validate_username(self, value):
        """Check if username is available."""
        if User.objects.filter(username=value).exists():
            raise serializers.ValidationError(
                "A user with this username already exists."
            )
        return value.lower()  # Always store lowercase
    
    def validate_email(self, value):
        """Check if email is available and valid."""
        if User.objects.filter(email=value).exists():
            raise serializers.ValidationError(
                "A user with this email already exists."
            )
        
        # Additional email validation
        if value.endswith('@tempmail.com'):
            raise serializers.ValidationError(
                "Temporary email addresses are not allowed."
            )
            
        return value.lower()
    
    def validate_password(self, value):
        """Custom password validation."""
        if value.isdigit():
            raise serializers.ValidationError(
                "Password cannot be entirely numeric."
            )
        
        if len(set(value)) < 4:
            raise serializers.ValidationError(
                "Password must contain at least 4 different characters."
            )
            
        return value
```

### Object-Level Validation
Validate across multiple fields:

```python
class UserRegistrationSerializer(serializers.Serializer):
    # ... field definitions ...
    
    def validate(self, attrs):
        """Cross-field validation."""
        password = attrs.get('password')
        confirm_password = attrs.get('confirm_password')
        
        if password != confirm_password:
            raise serializers.ValidationError({
                'confirm_password': 'Passwords do not match.'
            })
        
        username = attrs.get('username', '')
        if password and username.lower() in password.lower():
            raise serializers.ValidationError({
                'password': 'Password cannot contain your username.'
            })
        
        # Remove confirm_password from validated data
        attrs.pop('confirm_password', None)
        return attrs
```

### Custom Validators
Create reusable validation logic:

```python
# common/validators.py
from django.core.exceptions import ValidationError
import re

def validate_phone_number(value):
    """Validate phone number format."""
    pattern = r'^\+?1?\d{9,15}$'
    if not re.match(pattern, value):
        raise ValidationError(
            'Phone number must be entered in the format: "+999999999". '
            'Up to 15 digits allowed.'
        )

def validate_no_profanity(value):
    """Check for profanity in text fields."""
    profanity_list = ['badword1', 'badword2']  # In real app, use a proper library
    if any(word in value.lower() for word in profanity_list):
        raise ValidationError('Content contains inappropriate language.')

class FileValidator:
    """Reusable file validator."""
    
    def __init__(self, max_size_mb=5, allowed_extensions=None):
        self.max_size_mb = max_size_mb
        self.allowed_extensions = allowed_extensions or ['jpg', 'jpeg', 'png', 'pdf']
    
    def __call__(self, value):
        # Check file size
        if value.size > self.max_size_mb * 1024 * 1024:
            raise ValidationError(f'File size cannot exceed {self.max_size_mb}MB.')
        
        # Check file extension
        extension = value.name.split('.')[-1].lower()
        if extension not in self.allowed_extensions:
            raise ValidationError(
                f'File type not supported. Allowed types: {", ".join(self.allowed_extensions)}'
            )

# Usage in serializers
class ProfileUpdateSerializer(serializers.Serializer):
    phone = serializers.CharField(validators=[validate_phone_number])
    bio = serializers.CharField(validators=[validate_no_profanity])
    avatar = serializers.FileField(
        validators=[FileValidator(max_size_mb=2, allowed_extensions=['jpg', 'png'])]
    )
```

## Step 3: Handling Nested Relationships

### Simple Nested Serialization
Display related data:

```python
class AuthorSerializer(serializers.Serializer):
    id = serializers.IntegerField()
    name = serializers.CharField()
    email = serializers.EmailField()

class CategorySerializer(serializers.Serializer):
    id = serializers.IntegerField()
    name = serializers.CharField()
    slug = serializers.SlugField()

class ArticleSerializer(serializers.Serializer):
    id = serializers.IntegerField()
    title = serializers.CharField()
    content = serializers.CharField()
    published_at = serializers.DateTimeField()
    
    # Nested relationships
    author = AuthorSerializer(read_only=True)
    category = CategorySerializer(read_only=True)
    tags = serializers.StringRelatedField(many=True, read_only=True)
    
    # Computed fields
    reading_time = serializers.SerializerMethodField()
    
    def get_reading_time(self, obj):
        """Estimate reading time in minutes."""
        words = len(obj.content.split())
        return max(1, words // 200)  # Assume 200 words per minute
```

### Writable Nested Relationships
Handle creation/updates with related objects:

```python
class ArticleCreateSerializer(serializers.Serializer):
    title = serializers.CharField(max_length=200)
    content = serializers.CharField()
    category_id = serializers.IntegerField()
    tag_names = serializers.ListField(
        child=serializers.CharField(max_length=50),
        required=False,
        allow_empty=True
    )
    
    def validate_category_id(self, value):
        """Ensure category exists."""
        try:
            Category.objects.get(id=value)
        except Category.DoesNotExist:
            raise serializers.ValidationError("Category does not exist.")
        return value
    
    def validate_tag_names(self, value):
        """Validate and normalize tag names."""
        # Remove duplicates and normalize
        normalized_tags = list(set(tag.strip().lower() for tag in value if tag.strip()))
        
        if len(normalized_tags) > 10:
            raise serializers.ValidationError("Maximum 10 tags allowed.")
            
        return normalized_tags
    
    def create(self, validated_data):
        """Create article with tags."""
        tag_names = validated_data.pop('tag_names', [])
        
        # Create the article
        article = Article.objects.create(
            author=self.context['request'].user,
            **validated_data
        )
        
        # Handle tags
        for tag_name in tag_names:
            tag, created = Tag.objects.get_or_create(name=tag_name)
            article.tags.add(tag)
        
        return article
```

### Deep Nested Relationships
Handle complex nested structures:

```python
class OrderItemCreateSerializer(serializers.Serializer):
    product_id = serializers.IntegerField()
    quantity = serializers.IntegerField(min_value=1, max_value=100)
    
    def validate_product_id(self, value):
        try:
            product = Product.objects.get(id=value)
            if not product.is_available:
                raise serializers.ValidationError("Product is not available.")
        except Product.DoesNotExist:
            raise serializers.ValidationError("Product does not exist.")
        return value

class OrderCreateSerializer(serializers.Serializer):
    items = OrderItemCreateSerializer(many=True, min_length=1, max_length=50)
    shipping_address = serializers.CharField(max_length=500)
    notes = serializers.CharField(required=False, allow_blank=True)
    
    def validate_items(self, value):
        """Validate items and check for duplicates."""
        product_ids = [item['product_id'] for item in value]
        
        if len(product_ids) != len(set(product_ids)):
            raise serializers.ValidationError(
                "Duplicate products are not allowed."
            )
        
        return value
    
    def validate(self, attrs):
        """Calculate totals and validate business rules."""
        items = attrs['items']
        total_amount = 0
        total_items = 0
        
        for item_data in items:
            product = Product.objects.get(id=item_data['product_id'])
            quantity = item_data['quantity']
            
            # Check stock
            if product.stock < quantity:
                raise serializers.ValidationError({
                    'items': f'Insufficient stock for {product.name}. '
                             f'Available: {product.stock}, Requested: {quantity}'
                })
            
            total_amount += product.price * quantity
            total_items += quantity
        
        # Business rule: minimum order amount
        if total_amount < 10.00:
            raise serializers.ValidationError(
                'Minimum order amount is $10.00'
            )
        
        # Store calculated values for use in create()
        attrs['_calculated_total'] = total_amount
        attrs['_calculated_item_count'] = total_items
        
        return attrs
    
    def create(self, validated_data):
        """Create order with items atomically."""
        from django.db import transaction
        
        items_data = validated_data.pop('items')
        calculated_total = validated_data.pop('_calculated_total')
        
        with transaction.atomic():
            # Create the order
            order = Order.objects.create(
                user=self.context['request'].user,
                total_amount=calculated_total,
                **validated_data
            )
            
            # Create order items
            for item_data in items_data:
                product = Product.objects.select_for_update().get(
                    id=item_data['product_id']
                )
                quantity = item_data['quantity']
                
                # Update stock
                product.stock -= quantity
                product.save()
                
                # Create order item
                OrderItem.objects.create(
                    order=order,
                    product=product,
                    quantity=quantity,
                    unit_price=product.price
                )
            
            return order
```

## Step 4: Performance Optimisation

### Optimise Database Queries
Prevent N+1 queries in serializers:

```python
# ❌ BAD: This causes N+1 queries
class AuthorSerializer(serializers.ModelSerializer):
    book_count = serializers.SerializerMethodField()
    
    def get_book_count(self, obj):
        return obj.books.count()  # Queries database for each author!

# ✅ GOOD: Use annotations in your selector
def list_authors_with_book_counts():
    return Author.objects.annotate(
        book_count=Count('books')
    ).prefetch_related('books')

class AuthorSerializer(serializers.Serializer):
    id = serializers.IntegerField()
    name = serializers.CharField()
    book_count = serializers.IntegerField()  # Uses annotated value
```

### Use `to_representation` for Complex Output
Override for performance-sensitive transformations:

```python
class OptimizedTaskSerializer(serializers.ModelSerializer):
    class Meta:
        model = Task
        fields = ['id', 'title', 'completed', 'created_at']
    
    def to_representation(self, instance):
        """Optimised representation with minimal database hits."""
        # Get basic representation
        data = super().to_representation(instance)
        
        # Add computed fields efficiently
        request = self.context.get('request')
        if request and hasattr(request, 'user'):
            data['is_owner'] = instance.created_by_id == request.user.id
        
        # Format dates consistently
        if instance.created_at:
            data['created_at'] = instance.created_at.strftime('%Y-%m-%d %H:%M:%S')
        
        return data
```

### Conditional Field Inclusion
Include fields based on context:

```python
class FlexibleUserSerializer(serializers.ModelSerializer):
    class Meta:
        model = User
        fields = ['id', 'username', 'email', 'first_name', 'last_name', 'is_active']
    
    def __init__(self, *args, **kwargs):
        # Get fields to include from context
        context = kwargs.get('context', {})
        include_fields = context.get('include_fields')
        exclude_fields = context.get('exclude_fields')
        
        super().__init__(*args, **kwargs)
        
        if include_fields:
            # Only include specified fields
            allowed = set(include_fields)
            existing = set(self.fields)
            for field_name in existing - allowed:
                self.fields.pop(field_name)
        
        if exclude_fields:
            # Remove specified fields
            for field_name in exclude_fields:
                self.fields.pop(field_name, None)
    
    def to_representation(self, instance):
        data = super().to_representation(instance)
        
        # Add profile data only if requested
        request = self.context.get('request')
        if request and request.GET.get('include_profile'):
            try:
                profile = instance.profile
                data['profile'] = {
                    'bio': profile.bio,
                    'avatar_url': profile.avatar.url if profile.avatar else None
                }
            except AttributeError:
                pass  # No profile
        
        return data

# Usage in views
class UserListView(generics.ListAPIView):
    def get_serializer_context(self):
        context = super().get_serializer_context()
        
        # Allow clients to specify fields
        include_fields = self.request.GET.get('fields')
        if include_fields:
            context['include_fields'] = include_fields.split(',')
            
        return context
```

## Step 5: Error Handling in Serializers

### Comprehensive Error Messages
Provide helpful error messages:

```python
class TaskCreateSerializer(serializers.Serializer):
    title = serializers.CharField(
        max_length=200,
        error_messages={
            'required': 'Task title is required.',
            'max_length': 'Task title cannot exceed 200 characters.',
            'blank': 'Task title cannot be empty.'
        }
    )
    
    due_date = serializers.DateTimeField(
        required=False,
        error_messages={
            'invalid': 'Please provide a valid date and time in ISO format (YYYY-MM-DDTHH:MM:SSZ).'
        }
    )
    
    def validate_title(self, value):
        """Custom title validation with helpful messages."""
        if not value.strip():
            raise serializers.ValidationError(
                "Task title cannot be just whitespace."
            )
        
        # Check for forbidden words
        forbidden_words = ['spam', 'test123']
        if any(word in value.lower() for word in forbidden_words):
            raise serializers.ValidationError(
                f"Task title cannot contain: {', '.join(forbidden_words)}"
            )
        
        # Check for existing task with same title
        request = self.context.get('request')
        if request and hasattr(request, 'user'):
            if Task.objects.filter(
                created_by=request.user,
                title__iexact=value.strip()
            ).exists():
                raise serializers.ValidationError(
                    "You already have a task with this title."
                )
        
        return value.strip()
```

### Handle External API Validation
Validate against external services:

```python
class EmailSubscriptionSerializer(serializers.Serializer):
    email = serializers.EmailField()
    
    def validate_email(self, value):
        """Validate email against external service."""
        import requests
        from django.conf import settings
        
        # Skip validation in tests
        if settings.TESTING:
            return value
            
        try:
            # Call email validation service
            response = requests.get(
                f"https://api.emailvalidation.com/check/{value}",
                headers={'API-Key': settings.EMAIL_VALIDATION_KEY},
                timeout=5
            )
            
            if response.status_code == 200:
                data = response.json()
                if not data.get('valid'):
                    reason = data.get('reason', 'Invalid email address')
                    raise serializers.ValidationError(f"Email validation failed: {reason}")
            else:
                # Log the error but don't fail validation
                logger.warning(f"Email validation service error: {response.status_code}")
                
        except requests.RequestException:
            # Log the error but don't fail validation
            logger.warning("Email validation service unavailable")
            
        return value
```

## Step 6: Testing Serializers

Write comprehensive tests for your serializers:

```python
# tests/test_serializers/test_task_serializers.py
import pytest
from django.contrib.auth.models import User
from apps.tasks.api.v1.serializers import TaskCreateSerializer, TaskSerializer
from tests.factories import UserFactory, TaskFactory

class TestTaskCreateSerializer:
    
    def test_valid_data(self):
        """Test serializer with valid data."""
        data = {
            'title': 'Complete project',
            'description': 'Finish the DRF project',
            'due_date': '2024-12-31T23:59:59Z',
            'priority': 'high'
        }
        
        serializer = TaskCreateSerializer(data=data)
        assert serializer.is_valid()
        assert serializer.validated_data['title'] == 'Complete project'
    
    def test_missing_required_field(self):
        """Test serializer with missing required field."""
        data = {
            'description': 'Missing title',
        }
        
        serializer = TaskCreateSerializer(data=data)
        assert not serializer.is_valid()
        assert 'title' in serializer.errors
        assert 'required' in str(serializer.errors['title']).lower()
    
    def test_invalid_priority(self):
        """Test serializer with invalid priority value."""
        data = {
            'title': 'Test task',
            'priority': 'invalid_priority'
        }
        
        serializer = TaskCreateSerializer(data=data)
        assert not serializer.is_valid()
        assert 'priority' in serializer.errors
    
    def test_duplicate_title_validation(self):
        """Test validation against duplicate titles."""
        user = UserFactory()
        TaskFactory(created_by=user, title='Existing Task')
        
        data = {
            'title': 'Existing Task',
            'description': 'This should fail'
        }
        
        # Mock request context
        class MockRequest:
            user = user
        
        serializer = TaskCreateSerializer(
            data=data,
            context={'request': MockRequest()}
        )
        
        assert not serializer.is_valid()
        assert 'title' in serializer.errors
        assert 'already have a task' in str(serializer.errors['title']).lower()
    
    def test_title_whitespace_cleaning(self):
        """Test that title whitespace is properly cleaned."""
        data = {
            'title': '  Spaced Title  ',
        }
        
        serializer = TaskCreateSerializer(data=data)
        assert serializer.is_valid()
        assert serializer.validated_data['title'] == 'Spaced Title'

class TestTaskSerializer:
    
    @pytest.mark.django_db
    def test_output_format(self):
        """Test serializer output format."""
        user = UserFactory(username='testuser')
        task = TaskFactory(
            created_by=user,
            title='Test Task',
            completed=False
        )
        
        serializer = TaskSerializer(task)
        data = serializer.data
        
        # Check required fields
        assert 'id' in data
        assert 'title' in data
        assert 'completed' in data
        assert 'created_by' in data
        
        # Check computed fields
        assert 'is_overdue' in data
        assert 'days_until_due' in data
        
        # Check values
        assert data['title'] == 'Test Task'
        assert data['created_by'] == 'testuser'
        assert data['completed'] is False
    
    @pytest.mark.django_db
    def test_overdue_calculation(self):
        """Test overdue calculation."""
        from django.utils import timezone
        from datetime import timedelta
        
        user = UserFactory()
        
        # Create overdue task
        overdue_task = TaskFactory(
            created_by=user,
            due_date=timezone.now() - timedelta(days=1),
            completed=False
        )
        
        serializer = TaskSerializer(overdue_task)
        assert serializer.data['is_overdue'] is True
        
        # Create completed task (not overdue even if past due date)
        completed_task = TaskFactory(
            created_by=user,
            due_date=timezone.now() - timedelta(days=1),
            completed=True
        )
        
        serializer = TaskSerializer(completed_task)
        assert serializer.data['is_overdue'] is False
```

## Common Patterns and Best Practices

### 1. **Separate Concerns**
Use different serializers for different purposes:

```python
# Input validation
class TaskCreateSerializer(serializers.Serializer): pass

# Output representation  
class TaskSerializer(serializers.Serializer): pass

# Updates with different rules
class TaskUpdateSerializer(serializers.Serializer): pass
```

### 2. **Use `source` Parameter**
Map different field names:

```python
class TaskSerializer(serializers.Serializer):
    task_id = serializers.IntegerField(source='id')
    task_title = serializers.CharField(source='title')
    owner_name = serializers.CharField(source='created_by.get_full_name')
```

### 3. **Validate Business Rules**
Keep business logic in services, validation in serializers:

```python
class OrderCreateSerializer(serializers.Serializer):
    def validate(self, attrs):
        # ✅ GOOD: Data format validation
        if not attrs.get('items'):
            raise ValidationError("Order must have items")
        
        # ❌ AVOID: Complex business logic here
        # Instead, call a service method
        return attrs
```

### 4. **Handle Timezone Awareness**
Always work with timezone-aware datetimes:

```python
class EventSerializer(serializers.Serializer):
    start_time = serializers.DateTimeField()
    
    def validate_start_time(self, value):
        from django.utils import timezone
        
        # Ensure timezone awareness
        if timezone.is_naive(value):
            value = timezone.make_aware(value)
        
        if value < timezone.now():
            raise serializers.ValidationError(
                "Start time cannot be in the past"
            )
        
        return value
```

## Pro Tips 💡

1. **Keep serializers focused**: One purpose per serializer
2. **Use meaningful error messages**: Help users fix their input
3. **Validate early**: Catch errors before they hit business logic
4. **Test thoroughly**: Include edge cases and error scenarios
5. **Optimise for performance**: Use annotations and avoid N+1 queries
6. **Document complex validation**: Explain business rules clearly
7. **Use `write_only` for sensitive fields**: Never expose passwords in output

---

**Next Recipe:** [Views and Services →](05-views-and-services.md)