# Recipe 7: Database Queries & Performance 🚀

> Optimise your database queries and avoid the N+1 problem

## What You'll Learn

By the end of this recipe, you'll know how to:

- ✅ Avoid the dreaded N+1 query problem
- ✅ Use select_related and prefetch_related effectively
- ✅ Write efficient selectors for data retrieval
- ✅ Optimise queries with annotations and aggregations
- ✅ Monitor and debug query performance
- ✅ Handle large datasets efficiently

## The Problem

Most Django developers write queries that look efficient but perform terribly:

```python
# ❌ BAD: This creates N+1 queries!
def get_tasks_with_users():
    tasks = Task.objects.all()  # 1 query
    for task in tasks:
        print(task.created_by.username)  # N queries (one per task!)
    
# ❌ BAD: Fetching data you don't need
def get_task_summaries():
    return Task.objects.all()  # Fetches ALL columns
    
# ❌ BAD: No database-level filtering/aggregation
def get_user_task_stats(user):
    tasks = Task.objects.filter(created_by=user)  # Fetch all tasks
    completed = [t for t in tasks if t.completed]   # Filter in Python
    return len(completed)  # Count in Python
```

**The result?** Slow APIs that don't scale.

## The Solution: Smart Query Optimisation

Use Django's query optimisation features and write database-efficient code.

## Step 1: Understanding Query Problems

### The N+1 Problem

```python
# This innocent-looking code is a performance killer:
def list_tasks_bad():
    tasks = Task.objects.all()  # 1 query
    
    for task in tasks:
        print(f"Task: {task.title}")
        print(f"Author: {task.created_by.username}")    # Query per task!
        print(f"Category: {task.category.name}")        # Query per task!
        
        for comment in task.comments.all():             # Query per task!
            print(f"Comment by: {comment.user.username}") # Query per comment!

# With 10 tasks having 5 comments each:
# 1 (tasks) + 10 (users) + 10 (categories) + 10 (comments) + 50 (comment users) = 81 queries!
```

### Django Debug Toolbar Shows the Problem

```python
# In your view, check query count:
from django.db import connection

def my_view(request):
    # Your code here
    print(f"Total queries: {len(connection.queries)}")
    # You should see 1-5 queries, not 50+
```

## Step 2: Query Optimisation Techniques

### Use select_related for ForeignKey and OneToOne

```python
# ❌ BAD: N+1 queries
def get_tasks_bad():
    tasks = Task.objects.all()
    for task in tasks:
        print(task.created_by.username)  # Separate query each time

# ✅ GOOD: Single JOIN query
def get_tasks_good():
    tasks = Task.objects.select_related('created_by')  # JOIN user table
    for task in tasks:
        print(task.created_by.username)  # No additional query!
```

### Use prefetch_related for ManyToMany and Reverse ForeignKey

```python
# ❌ BAD: N+1 queries for many-to-many
def get_tasks_with_tags_bad():
    tasks = Task.objects.all()
    for task in tasks:
        for tag in task.tags.all():  # Query per task!
            print(tag.name)

# ✅ GOOD: Separate optimised query for related objects
def get_tasks_with_tags_good():
    tasks = Task.objects.prefetch_related('tags')  # Separate query for all tags
    for task in tasks:
        for tag in task.tags.all():  # Uses prefetched data!
            print(tag.name)
```

### Complex Prefetching with Prefetch Objects

```python
from django.db.models import Prefetch

# ✅ ADVANCED: Custom prefetch with filtering
def get_tasks_with_recent_comments():
    recent_comments = Comment.objects.filter(
        created_at__gte=timezone.now() - timedelta(days=7)
    ).select_related('user')
    
    tasks = Task.objects.prefetch_related(
        Prefetch(
            'comments',
            queryset=recent_comments,
            to_attr='recent_comments'
        )
    )
    
    for task in tasks:
        for comment in task.recent_comments:  # Only recent comments, users pre-loaded
            print(f"{comment.user.username}: {comment.content}")
```

## Step 3: Efficient Selector Patterns

Create a separate `selectors.py` module for optimised queries:

```python
# apps/tasks/selectors.py
from django.db.models import QuerySet, Prefetch, Q, Count, Avg, Sum, F
from django.contrib.auth.models import User
from .models import Task, Comment, Tag

def list_tasks_for_user(*, user_id: int) -> QuerySet[Task]:
    """
    Get all tasks for a user with optimised loading.
    
    This single query loads:
    - Tasks
    - User info (via select_related)
    - All tags (via prefetch_related)
    - Recent comments with user info
    """
    return (
        Task.objects
        .filter(created_by_id=user_id, deleted_at__isnull=True)
        .select_related('created_by', 'category')  # JOIN these tables
        .prefetch_related(
            'tags',  # Separate query for tags
            Prefetch(
                'comments',
                queryset=Comment.objects.select_related('user').order_by('-created_at')[:5],
                to_attr='recent_comments'
            )
        )
        .order_by('-created_at')
    )

def get_task_with_full_details(*, task_id: int, user_id: int) -> Task:
    """
    Get a single task with all related data optimised.
    """
    return (
        Task.objects
        .select_related('created_by', 'category', 'assigned_to')
        .prefetch_related(
            'tags',
            Prefetch(
                'comments',
                queryset=Comment.objects.select_related('user').order_by('created_at')
            ),
            'attachments'
        )
        .get(id=task_id, created_by_id=user_id)
    )

def list_tasks_with_stats(*, user_id: int) -> QuerySet[Task]:
    """
    Get tasks with computed statistics using database aggregation.
    """
    return (
        Task.objects
        .filter(created_by_id=user_id)
        .select_related('created_by')
        .annotate(
            comment_count=Count('comments'),
            avg_rating=Avg('comments__rating'),
            total_time_spent=Sum('time_entries__hours'),
            is_overdue=Case(
                When(
                    Q(due_date__lt=timezone.now()) & Q(completed=False),
                    then=Value(True)
                ),
                default=Value(False),
                output_field=BooleanField()
            )
        )
        .order_by('-created_at')
    )

def search_tasks(*, user_id: int, query: str, category_id: int = None) -> QuerySet[Task]:
    """
    Search tasks with filters, optimised for performance.
    """
    queryset = (
        Task.objects
        .filter(created_by_id=user_id)
        .select_related('created_by', 'category')
    )
    
    # Full-text search (adjust based on your database)
    if query:
        queryset = queryset.filter(
            Q(title__icontains=query) | 
            Q(description__icontains=query) |
            Q(tags__name__icontains=query)
        ).distinct()
    
    # Filter by category
    if category_id:
        queryset = queryset.filter(category_id=category_id)
    
    return queryset.order_by('-created_at')

def get_user_task_statistics(*, user_id: int) -> dict:
    """
    Get user statistics with a single query using aggregation.
    """
    stats = (
        Task.objects
        .filter(created_by_id=user_id)
        .aggregate(
            total_tasks=Count('id'),
            completed_tasks=Count('id', filter=Q(completed=True)),
            pending_tasks=Count('id', filter=Q(completed=False)),
            overdue_tasks=Count(
                'id', 
                filter=Q(due_date__lt=timezone.now(), completed=False)
            ),
            avg_completion_time=Avg('completion_time'),
            total_time_spent=Sum('time_entries__hours')
        )
    )
    
    # Add computed fields
    if stats['total_tasks'] > 0:
        stats['completion_rate'] = (
            stats['completed_tasks'] / stats['total_tasks'] * 100
        )
    else:
        stats['completion_rate'] = 0
    
    return stats
```

## Step 4: Using Annotations for Complex Logic

Move calculations to the database instead of Python:

```python
# ❌ BAD: Calculating in Python (slow, memory-intensive)
def get_tasks_with_priority_bad():
    tasks = []
    for task in Task.objects.all():
        # Multiple database hits per task
        comment_count = task.comments.count()
        days_overdue = (timezone.now().date() - task.due_date.date()).days if task.due_date else 0
        
        # Python calculations
        if days_overdue > 7:
            priority_score = 10
        elif comment_count > 5:
            priority_score = 8
        else:
            priority_score = 5
            
        task.priority_score = priority_score
        tasks.append(task)
    
    return sorted(tasks, key=lambda t: t.priority_score, reverse=True)

# ✅ GOOD: Database-level calculations (fast, efficient)
def get_tasks_with_priority_good():
    from django.db.models import Case, When, Value, IntegerField
    
    return (
        Task.objects
        .select_related('created_by')
        .annotate(
            comment_count=Count('comments'),
            days_overdue=Case(
                When(
                    due_date__isnull=False,
                    then=ExtractDay(timezone.now() - F('due_date'))
                ),
                default=Value(0),
                output_field=IntegerField()
            ),
            priority_score=Case(
                When(days_overdue__gt=7, then=Value(10)),
                When(comment_count__gt=5, then=Value(8)),
                default=Value(5),
                output_field=IntegerField()
            )
        )
        .order_by('-priority_score', '-created_at')
    )
```

## Step 5: Efficient Pagination

Handle large datasets properly:

```python
# apps/tasks/selectors.py (continued)

def paginate_tasks_efficiently(
    *,
    user_id: int,
    page: int = 1,
    per_page: int = 20,
    filters: dict = None
) -> dict:
    """
    Efficiently paginate tasks with minimal database impact.
    """
    queryset = (
        Task.objects
        .filter(created_by_id=user_id)
        .select_related('created_by', 'category')
        .prefetch_related('tags')
    )
    
    # Apply filters if provided
    if filters:
        if filters.get('completed') is not None:
            queryset = queryset.filter(completed=filters['completed'])
        
        if filters.get('priority'):
            queryset = queryset.filter(priority=filters['priority'])
            
        if filters.get('due_soon'):
            next_week = timezone.now() + timedelta(days=7)
            queryset = queryset.filter(
                due_date__lte=next_week,
                due_date__gte=timezone.now(),
                completed=False
            )
    
    # Use cursor pagination for large datasets
    from django.core.paginator import Paginator
    
    paginator = Paginator(queryset, per_page)
    page_obj = paginator.get_page(page)
    
    return {
        'tasks': page_obj,
        'has_next': page_obj.has_next(),
        'has_previous': page_obj.has_previous(),
        'total_count': paginator.count,
        'num_pages': paginator.num_pages,
    }

def get_tasks_cursor_paginated(
    *,
    user_id: int,
    cursor: str = None,
    per_page: int = 20
) -> dict:
    """
    Cursor-based pagination for consistent ordering with large datasets.
    Better than offset pagination for large tables.
    """
    queryset = (
        Task.objects
        .filter(created_by_id=user_id)
        .select_related('created_by')
        .order_by('-created_at', '-id')  # Consistent ordering
    )
    
    if cursor:
        # Decode cursor to get last seen timestamp and ID
        import base64
        import json
        
        try:
            cursor_data = json.loads(base64.b64decode(cursor))
            last_created_at = datetime.fromisoformat(cursor_data['created_at'])
            last_id = cursor_data['id']
            
            queryset = queryset.filter(
                Q(created_at__lt=last_created_at) |
                Q(created_at=last_created_at, id__lt=last_id)
            )
        except Exception:
            pass  # Invalid cursor, start from beginning
    
    tasks = list(queryset[:per_page + 1])  # Get one extra to check if there's more
    
    has_next = len(tasks) > per_page
    if has_next:
        tasks = tasks[:-1]  # Remove the extra item
    
    # Create next cursor
    next_cursor = None
    if has_next and tasks:
        last_task = tasks[-1]
        cursor_data = {
            'created_at': last_task.created_at.isoformat(),
            'id': last_task.id
        }
        next_cursor = base64.b64encode(
            json.dumps(cursor_data).encode()
        ).decode()
    
    return {
        'tasks': tasks,
        'next_cursor': next_cursor,
        'has_next': has_next
    }
```

## Step 6: Monitoring Query Performance

### Django Debug Toolbar (Development)

```python
# settings/local.py
if DEBUG:
    INSTALLED_APPS += ['debug_toolbar']
    MIDDLEWARE += ['debug_toolbar.middleware.DebugToolbarMiddleware']
    
    DEBUG_TOOLBAR_CONFIG = {
        'SHOW_TOOLBAR_CALLBACK': lambda request: True,
    }
```

### Custom Query Monitoring

```python
# common/middleware.py
import time
import logging
from django.db import connection

logger = logging.getLogger('query_performance')

class QueryCountMiddleware:
    def __init__(self, get_response):
        self.get_response = get_response

    def __call__(self, request):
        # Reset query count
        initial_queries = len(connection.queries)
        start_time = time.time()
        
        response = self.get_response(request)
        
        # Log query performance
        query_count = len(connection.queries) - initial_queries
        query_time = time.time() - start_time
        
        if query_count > 10:  # Alert on high query counts
            logger.warning(
                f"High query count: {query_count} queries for {request.path}",
                extra={
                    'path': request.path,
                    'query_count': query_count,
                    'query_time': query_time,
                    'user': getattr(request, 'user', None)
                }
            )
        
        # Add header for debugging
        response['X-Query-Count'] = str(query_count)
        response['X-Query-Time'] = f"{query_time:.3f}s"
        
        return response
```

### Query Analysis Tools

```python
# management/commands/analyze_queries.py
from django.core.management.base import BaseCommand
from django.db import connection
from django.test.utils import override_settings

class Command(BaseCommand):
    help = 'Analyze query performance for common operations'

    @override_settings(DEBUG=True)
    def handle(self, *args, **options):
        from apps.tasks.selectors import list_tasks_for_user
        
        # Clear query log
        connection.queries_log.clear()
        
        # Run the operation
        user_id = 1
        tasks = list(list_tasks_for_user(user_id=user_id)[:10])
        
        # Analyze queries
        total_queries = len(connection.queries)
        total_time = sum(float(q['time']) for q in connection.queries)
        
        self.stdout.write(f"Operation: list_tasks_for_user")
        self.stdout.write(f"Total queries: {total_queries}")
        self.stdout.write(f"Total time: {total_time:.3f}s")
        
        if total_queries > 5:
            self.stdout.write(
                self.style.WARNING(f"High query count detected!")
            )
            
        # Show individual queries
        for i, query in enumerate(connection.queries, 1):
            self.stdout.write(f"\nQuery {i}: {query['time']}s")
            self.stdout.write(query['sql'][:200] + "...")
```

## Step 7: Common Query Patterns

### Batch Operations

```python
# ❌ BAD: Individual saves (N queries)
def mark_tasks_complete_bad(task_ids):
    for task_id in task_ids:
        task = Task.objects.get(id=task_id)
        task.completed = True
        task.save()  # Individual query per task

# ✅ GOOD: Bulk update (1 query)
def mark_tasks_complete_good(task_ids):
    Task.objects.filter(id__in=task_ids).update(
        completed=True,
        updated_at=timezone.now()
    )

# ✅ BETTER: Bulk update with additional processing
def mark_tasks_complete_best(task_ids, user_id):
    from django.db import transaction
    
    with transaction.atomic():
        # Bulk update
        updated_count = Task.objects.filter(
            id__in=task_ids,
            created_by_id=user_id  # Security check
        ).update(
            completed=True,
            completed_at=timezone.now(),
            updated_at=timezone.now()
        )
        
        # Log the bulk operation
        TaskHistory.objects.create(
            user_id=user_id,
            action='bulk_complete',
            details={'task_count': updated_count}
        )
        
        return updated_count
```

### Conditional Queries

```python
def get_tasks_with_conditions(*, user_id: int, filters: dict):
    """
    Build queries conditionally to avoid unnecessary JOINs.
    """
    queryset = Task.objects.filter(created_by_id=user_id)
    
    # Only join user table if we need user data
    if filters.get('include_user_info'):
        queryset = queryset.select_related('created_by')
    
    # Only prefetch tags if we need them
    if filters.get('include_tags'):
        queryset = queryset.prefetch_related('tags')
    
    # Only join category if filtering by it
    if filters.get('category_id'):
        queryset = queryset.select_related('category').filter(
            category_id=filters['category_id']
        )
    
    return queryset
```

## Step 8: Advanced Optimisation Techniques

### Database Indexes

```python
# models.py - Add strategic indexes
class Task(models.Model):
    created_by = models.ForeignKey(User, on_delete=models.CASCADE)
    completed = models.BooleanField(default=False)
    priority = models.CharField(max_length=10)
    due_date = models.DateTimeField(null=True, blank=True)
    created_at = models.DateTimeField(auto_now_add=True)
    
    class Meta:
        indexes = [
            # Composite indexes for common query patterns
            models.Index(fields=['created_by', 'completed'], name='task_user_completed'),
            models.Index(fields=['created_by', '-created_at'], name='task_user_recent'),
            models.Index(fields=['due_date', 'completed'], name='task_due_pending'),
            
            # Partial index for incomplete tasks only (PostgreSQL)
            models.Index(
                fields=['created_by', 'priority'],
                name='task_user_priority_pending',
                condition=models.Q(completed=False)
            ),
        ]
```

### Raw SQL When Needed

```python
# For complex queries that are hard to express in ORM
def get_complex_task_stats(user_id: int):
    """
    Complex statistics that are more efficient in raw SQL.
    """
    from django.db import connection
    
    with connection.cursor() as cursor:
        cursor.execute("""
            SELECT 
                DATE(created_at) as date,
                COUNT(*) as total_tasks,
                COUNT(CASE WHEN completed THEN 1 END) as completed_tasks,
                AVG(CASE 
                    WHEN completed AND completed_at IS NOT NULL 
                    THEN EXTRACT(EPOCH FROM (completed_at - created_at))/3600 
                END) as avg_completion_hours
            FROM tasks_task 
            WHERE created_by_id = %s 
                AND created_at >= CURRENT_DATE - INTERVAL '30 days'
            GROUP BY DATE(created_at)
            ORDER BY date DESC
        """, [user_id])
        
        columns = [col[0] for col in cursor.description]
        return [dict(zip(columns, row)) for row in cursor.fetchall()]
```

## Step 9: Testing Query Performance

```python
# tests/test_performance/test_query_optimisation.py
import pytest
from django.test import TestCase, override_settings
from django.db import connection
from apps.tasks.selectors import list_tasks_for_user
from tests.factories import UserFactory, TaskFactory

@override_settings(DEBUG=True)
class QueryOptimizationTestCase(TestCase):
    
    def setUp(self):
        self.user = UserFactory()
        # Create test data
        TaskFactory.create_batch(20, created_by=self.user)
    
    def test_list_tasks_query_count(self):
        """Test that list_tasks_for_user uses an optimal number of queries."""
        # Clear query log
        connection.queries_log.clear()
        
        # Execute the operation
        tasks = list(list_tasks_for_user(user_id=self.user.id))
        
        # Check query count
        query_count = len(connection.queries)
        
        # Should be 3 queries max:
        # 1. Tasks with JOINs
        # 2. Tags (prefetch_related)  
        # 3. Comments (prefetch_related)
        self.assertLessEqual(query_count, 3, 
            f"Too many queries ({query_count}). Expected <= 3")
        
        # Verify data is loaded correctly
        self.assertEqual(len(tasks), 20)
        
        # Accessing related data should not trigger additional queries
        connection.queries_log.clear()
        for task in tasks[:5]:
            _ = task.created_by.username  # Should not query
            _ = list(task.tags.all())     # Should not query
        
        additional_queries = len(connection.queries)
        self.assertEqual(additional_queries, 0,
            "Accessing related data triggered additional queries")
    
    def test_query_performance_benchmark(self):
        """Benchmark query performance."""
        import time
        
        # Create more test data
        TaskFactory.create_batch(100, created_by=self.user)
        
        start_time = time.time()
        tasks = list(list_tasks_for_user(user_id=self.user.id))
        end_time = time.time()
        
        duration = end_time - start_time
        
        # Should complete in reasonable time
        self.assertLess(duration, 0.1,  # 100ms
            f"Query took too long: {duration:.3f}s")
        
        self.assertEqual(len(tasks), 120)  # 20 + 100
```

## Performance Monitoring Checklist

### Development
- [ ] Use Django Debug Toolbar
- [ ] Monitor query counts in views
- [ ] Profile slow operations
- [ ] Test with realistic data volumes

### Production
- [ ] Enable slow query logging
- [ ] Monitor database performance metrics
- [ ] Set up alerts for high query counts
- [ ] Regular performance reviews

## Pro Tips 💡

1. **Measure first**: Use tools to identify actual bottlenecks
2. **Think in sets**: Database operations work best on sets, not individual records
3. **Push work to the database**: Filtering, sorting, and aggregation are faster in SQL
4. **Use the right indexes**: But don't over-index (they slow down writes)
5. **Paginate everything**: Large datasets will kill your API performance
6. **Cache expensive queries**: But invalidate appropriately
7. **Test with realistic data**: 5 records vs 50,000 records behave very differently

---

**Next Recipe:** [Testing →](08-testing.md)