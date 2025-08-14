# Django DRF API Engineering Guide

> Succinct, production‑ready practices for building fast, predictable, and maintainable APIs with Django + DRF.

---

## 1) Golden Principles

* **Start from the contract.** Write/lock the OpenAPI spec first (drf‑spectacular), then code to it.
* **Keep controllers thin.** Views orchestrate; services contain business logic; models keep persistence rules.
* **Fail loud, return calm.** Rich logs/metrics internally; stable, minimal error payloads externally.
* **Measure, don’t guess.** Add timings for DB queries and view latency; profile slow endpoints before optimising.
* **Prefer idempotency.** Especially for writes; support safe retries.
* **Secure by default.** Least privilege, validated inputs, narrow CORS, secure headers.

---

## 2) Project Structure

```
project/
  config/
    settings/
      base.py
      prod.py
      staging.py
      local.py
  apps/
    billing/
      models.py
      services.py       # business logic
      selectors.py      # read/query helpers
      repositories.py   # optional: complex persistence ops
      tasks.py
      api/
        v1/
          serializers.py
          views.py
          urls.py
          filters.py
          permissions.py
  common/
    pagination.py
    responses.py
    exceptions.py
    middleware.py
  requirements/
    base.txt
    prod.txt
  tests/
    conftest.py
    factories/
```

**Selectors** read data efficiently (prefetches, annotations). **Services** encapsulate business rules & transactions. **Repositories** (optional) handle complex persistence patterns when models are too heavy.

---

## 3) Standard Response Shape

Prefer a **consistent, minimal envelope**.

```json
// Success (non‑paginated)
{
  "success": true,
  "data": { "id": "8e…", "total": "12.50" },
  "meta": { "request_id": "…", "version": "2025-08-11" }
}
```

```json
// Success (paginated lists)
{
  "success": true,
  "data": [ { "id": "…" }, { "id": "…" } ],
  "meta": {
    "request_id": "…",
    "version": "2025-08-11",
    "pagination": {
      "next_cursor": "eyJ…==",           // CursorPagination only; null if none
      "previous_cursor": null,             // CursorPagination only; null if none
      "next_url": "https://api.example.com/…?cursor=eyJ…==",    // optional convenience
      "previous_url": null,
      "has_next": true,
      "has_previous": false,
      "page_size": 50,
      "count": null                        // PageNumber/LimitOffset may set a number; cursor is null
    }
  }
}
```

```json
// Error
{
  "success": false,
  "error": {
    "code": "billing/insufficient_funds",
    "message": "Balance is too low to capture payment.",
    "details": {"balance": "2.00", "required": "12.50"}
  },
  "meta": { "request_id": "…" }
}
```

* `meta.request_id` comes from correlation middleware.
* `meta.version` is the API version served (see versioning).
* `meta.pagination` is **always** present on list endpoints (even when empty where appropriate).

**Renderer/ExceptionHandler**

```python
# common/responses.py
from urllib.parse import urlparse, parse_qs
from rest_framework.renderers import JSONRenderer


def _extract_cursor(url: str | None, param: str = "cursor"):
    if not url:
        return None
    try:
        qs = parse_qs(urlparse(url).query)
        return qs.get(param, [None])[0]
    except Exception:
        return None


class EnvelopeJSONRenderer(JSONRenderer):
    charset = "utf-8"  # explicit; DRF default
    format = "json"
    media_type = "application/json"

    def render(self, data, accepted_media_type=None, renderer_context=None):
        response = renderer_context["response"]
        request = renderer_context["request"]
        view = renderer_context.get("view")

        payload = {"meta": {"request_id": request.META.get("HTTP_X_REQUEST_ID")}}

        if 200 <= response.status_code < 400:
            # Normalise DRF pagination into meta.pagination
            if isinstance(data, dict) and "results" in data and ("next" in data or "previous" in data or "count" in data):
                items = data.get("results", [])
                next_url = data.get("next")
                prev_url = data.get("previous")
                page_size = getattr(getattr(view, "paginator", None), "page_size", None)
                pagination = {
                    "next_cursor": _extract_cursor(next_url),
                    "previous_cursor": _extract_cursor(prev_url),
                    "next_url": next_url,
                    "previous_url": prev_url,
                    "has_next": bool(next_url),
                    "has_previous": bool(prev_url),
                    "page_size": page_size,
                    "count": data.get("count"),
                }
                payload.update({"success": True, "data": items})
                payload["meta"]["pagination"] = {k: v for k, v in pagination.items() if v is not None}
            else:
                payload.update({"success": True, "data": data})
        else:
            # normalise DRF error format
            payload.update({"success": False, "error": _normalise_error(data)})
        return super().render(payload, accepted_media_type, renderer_context)

# common/exceptions.py
from rest_framework.views import exception_handler as drf_exception_handler

def exception_handler(exc, context):
    response = drf_exception_handler(exc, context)
    # Let EnvelopeJSONRenderer shape the body; just ensure DRF returns a Response
    return response
```

**settings**

```python
# JSON‑only by default; add Browsable API in local/dev only.
REST_FRAMEWORK = {
    "DEFAULT_RENDERER_CLASSES": [
        "common.responses.EnvelopeJSONRenderer",
    ],
    "DEFAULT_PARSER_CLASSES": [
        "rest_framework.parsers.JSONParser",
    ],
    "EXCEPTION_HANDLER": "common.exceptions.exception_handler",
}

# Local/dev toggle (e.g., DEBUG=True):
if DEBUG:
    REST_FRAMEWORK["DEFAULT_RENDERER_CLASSES"].append("rest_framework.renderers.BrowsableAPIRenderer")
```

> Note: With this renderer, DRF’s `CursorPagination`, `PageNumberPagination`, and `LimitOffsetPagination` are all reshaped so that items land in `data` and the page info lives in `meta.pagination`.

---

### 3.1) Renderers, Parsers & Content Negotiation (Explicit)

**Policy**

* **Renderers**: JSON only in production; Browsable API is dev‑only.
* **Parsers**: JSON only globally; override per‑view for uploads (multipart/form‑data) or plain files.
* **Content negotiation**: Prefer `Accept` header. Optional `?format=json` or `.json` suffix if needed.

**Per‑view overrides**

```python
from rest_framework.parsers import JSONParser, MultiPartParser, FormParser
from rest_framework.renderers import JSONRenderer

class UploadView(APIView):
    parser_classes = [MultiPartParser, FormParser]
    renderer_classes = [EnvelopeJSONRenderer]  # keep envelope even for uploads
```

**Vendor media types (with versioning)**

```python
class V1JSONRenderer(EnvelopeJSONRenderer):
    media_type = "application/vnd.myapi.v1+json"
    format = "json"

class V2JSONRenderer(EnvelopeJSONRenderer):
    media_type = "application/vnd.myapi.v2+json"
    format = "json"

# Per‑namespace or per‑view usage
class InvoiceViewSet(ModelViewSet):
    renderer_classes = [V2JSONRenderer]  # pairs well with AcceptHeaderVersioning
```

**Format suffixes (optional)**

```python
from rest_framework.urlpatterns import format_suffix_patterns
urlpatterns = format_suffix_patterns(urlpatterns, allowed=["json"])  # if you must expose ?format= / .json
```

**Data types & serialisation notes**

* DRF’s JSON renderer uses Django’s JSONEncoder:

  * `datetime` → ISO‑8601 (respecting `DATETIME_FORMAT`).
  * `Decimal` → string (preserves precision; recommended for money) or use integer minor units.
  * `UUID`/`date`/`time` serialised sensibly by default.
* Keep payloads compact (no pretty‑printing in prod). If you customise indentation, do it only in dev.

**CSV/NDJSON for exports (optional)** If you need streaming exports, add a dedicated renderer rather than overloading JSON endpoints.

```python
from rest_framework.renderers import BaseRenderer

class NDJSONRenderer(BaseRenderer):
    media_type = "application/x-ndjson"
    format = "ndjson"
    charset = "utf-8"
    def render(self, data, accepted_media_type=None, renderer_context=None):
        # expects an iterable of dicts
        lines = []
        for item in data or []:
            lines.append(json.dumps(item, separators=(",", ":")))
        return ("
".join(lines) + "
").encode("utf-8")

class ExportView(APIView):
    renderer_classes = [NDJSONRenderer]
```

**Security & caching**

* Always return a precise `Content-Type` (e.g., `application/json; charset=utf-8`).
* Do not enable YAML/XML renderers on public APIs unless strictly required.
* CDN caching is simpler and safer with path‑versioned JSON and a single renderer.

**Testing tips**

```python
@pytest.mark.django_db
def test_content_type_and_negotiation(api_client):
    r = api_client.get("/api/v1/…", HTTP_ACCEPT="application/json")
    assert r["Content-Type"].startswith("application/json")

    r2 = api_client.get("/api/v1/…?format=json")
    assert r2.status_code == 200
```

---

## 4) Versioning Strategy

### Goals

* Keep old clients working without surprises.
* Make additive changes easy; make breaking changes explicit and scheduled.
* Keep the codebase maintainable with **thin controllers** and versioned **serializers/views**, not duplicated business logic.

### Where to put the version?

**Recommended (default): Path/namespace versioning** – clear, cache/CDN friendly, trivial to route.

Alternative: **Accept‑Header versioning** with a vendor MIME or parameter for teams that require a single path (e.g., gateways that dislike path version churn).

#### DRF config (path/namespace)

```python
# settings.py
REST_FRAMEWORK.update({
    "DEFAULT_VERSIONING_CLASS": "rest_framework.versioning.NamespaceVersioning",
    "DEFAULT_VERSION": "v1",
    "ALLOWED_VERSIONS": ["v1", "v2"],
})

# urls.py
urlpatterns = [
    path("api/v1/", include((v1_urlpatterns, "v1"), namespace="v1")),
    path("api/v2/", include((v2_urlpatterns, "v2"), namespace="v2")),
]
```

#### DRF config (Accept header)

```python
# settings.py
REST_FRAMEWORK.update({
    "DEFAULT_VERSIONING_CLASS": "rest_framework.versioning.AcceptHeaderVersioning",
    "DEFAULT_VERSION": "1",
    "ALLOWED_VERSIONS": ["1", "2"],
})
```

**Client examples**

```
Accept: application/vnd.myapi.v2+json
# or
Accept: application/json; version=2
```

### Contract & SemVer

* Treat the API contract as **SemVer**:

  * **MAJOR** (v1 → v2): breaking changes only.
  * **MINOR**: additive, backwards compatible (new optional fields/endpoints).
  * **PATCH**: docs/bugfixes that don’t alter the contract.
* **Never** change field meanings or types within a major version.
* Adding new enum values can break strict clients – announce and document.

### Allowed changes in a major version

* Remove/rename fields, change error codes/shapes, switch pagination defaults, require new inputs. These **must** happen only in a new major.

### How to organise code per version

1. **Duplicate API layer only** (serializers/urls/views), keep **services/selectors shared**.

```python
# apps/billing/api/v2/serializers.py
class InvoiceV2Out(serializers.Serializer):
    id = serializers.UUIDField()
    created_at = serializers.DateTimeField()
    total_minor = serializers.IntegerField()  # changed field for v2

# apps/billing/api/v2/views.py
class InvoiceViewSet(ModelViewSet):
    def get_queryset(self):
        return selectors.list_invoices_for_customer_qs(self.kwargs["customer_id"])  # shared
```

2. **Single viewset with versioned serializers** (useful when changes are small):

```python
class InvoiceViewSet(ModelViewSet):
    serializer_map = {"v1": InvoiceV1Out, "v2": InvoiceV2Out}
    def get_serializer_class(self):
        return self.serializer_map.get(self.request.version, InvoiceV1Out)
```

### Deprecation workflow

* Maintain **max two active majors** (e.g., v1 + v2).
* When introducing v2:

  1. Mark v1 endpoints as deprecated in docs.
  2. Emit headers on v1 responses:

     * `Deprecation: true`
     * `Sunset: Wed, 11 Feb 2026 23:59:59 GMT`
     * `Link: <https://docs.myapi.com/changelog#v1-sunset>; rel="deprecation"`
  3. Keep v1 in place for a **minimum window** (e.g., 12 months) and track usage.

```python
# common/mixins.py
from django.utils.http import http_date
from django.utils.timezone import now

class DeprecationHeadersMixin:
    deprecation_date = None  # datetime
    deprecation_doc = None   # URL
    def finalize_response(self, request, response, *args, **kwargs):
        response = super().finalize_response(request, response, *args, **kwargs)
        if self.deprecation_date:
            response["Deprecation"] = "true"
            response["Sunset"] = http_date(self.deprecation_date.timestamp())
        if self.deprecation_doc:
            response["Link"] = f"<{self.deprecation_doc}>; rel=\"deprecation\""
        return response
```

### Documentation per version (drf‑spectacular)

```python
# urls.py
urlpatterns += [
    path("api/schema/v1/", SpectacularAPIView.as_view(api_version="v1"), name="schema-v1"),
    path("api/docs/v1/", SpectacularRedocView.as_view(url_name="schema-v1"), name="docs-v1"),
    path("api/schema/v2/", SpectacularAPIView.as_view(api_version="v2"), name="schema-v2"),
    path("api/docs/v2/", SpectacularRedocView.as_view(url_name="schema-v2"), name="docs-v2"),
]
```

Include change logs and **migration notes** between versions with request/response examples.

### Testing strategy

* Parametrise tests across versions to ensure parity where intended.

```python
import pytest
from rest_framework.test import APIClient

@pytest.mark.parametrize("base,accept,expect", [
    ("/api/v1/", None, "v1"),
    ("/api/v2/", None, "v2"),
])
@pytest.mark.django_db
def test_invoice_list_versions(base, accept, expect):
    c = APIClient()
    headers = {"HTTP_ACCEPT": accept} if accept else {}
    res = c.get(f"{base}customers/{some_uuid}/invoices/", **headers)
    assert res.status_code == 200
    assert res["X-Api-Version"] == expect
```

Add a tiny middleware to stamp `X-Api-Version` on every response for observability.

### Client guidance (put this in external docs)

* Clients should ignore unknown fields.
* Clients should not depend on key order or default page size.
* Prefer idempotent writes with `Idempotency-Key` to ease retries across versions.

---

## 5) Validation, Serializers, and DTOs

* **Serializer** for IO validation; **Service** for rules. Avoid business rules in serializers beyond simple field validation.
* Use `DecimalField` for money; store in minor units or DECIMAL with quantisation.
* Prefer explicit fields over `__all__`.

```python
# apps/billing/api/v1/serializers.py
from rest_framework import serializers

class ChargeCreateIn(serializers.Serializer):
    customer_id = serializers.UUIDField()
    amount = serializers.DecimalField(max_digits=12, decimal_places=2, min_value=0)
    idempotency_key = serializers.CharField(max_length=64, required=False)

class ChargeOut(serializers.Serializer):
    id = serializers.UUIDField()
    status = serializers.ChoiceField(choices=["authorised", "captured", "failed"])
    total = serializers.DecimalField(max_digits=12, decimal_places=2)
```

---

## 6) Views Thin, Services Thick

```python
# apps/billing/services.py
from django.db import transaction
from . import selectors

class InsufficientFunds(Exception):
    pass

@transaction.atomic
def create_charge(*, customer_id, amount, idempotency_key=None):
    customer = selectors.get_customer_for_update(customer_id)
    if customer.balance < amount:
        raise InsufficientFunds({"balance": customer.balance, "required": amount})
    charge = Charge.objects.create(customer=customer, total=amount, status="captured")
    customer.balance -= amount
    customer.save(update_fields=["balance"])
    return charge
```

```python
# apps/billing/api/v1/views.py
from rest_framework import status, views
from rest_framework.response import Response
from ..serializers import ChargeCreateIn, ChargeOut
from ... import services

class ChargeCreateView(views.APIView):
    def post(self, request):
        payload = ChargeCreateIn(data=request.data)
        payload.is_valid(raise_exception=True)
        try:
            charge = services.create_charge(**payload.validated_data)
        except services.InsufficientFunds as e:
            return Response(
                {"code": "billing/insufficient_funds", "message": "Balance is too low", "details": e.args[0]},
                status=status.HTTP_409_CONFLICT,
            )
        return Response(ChargeOut(charge).data, status=status.HTTP_201_CREATED)
```

---

## 7) Query Optimisation & N+1 Avoidance

* Always set `select_related` / `prefetch_related` in **selectors** (read paths).
* Annotate counts/sums server‑side; avoid per‑row Python aggregation.
* Use cursor pagination for large, ordered datasets.

```python
# apps/billing/selectors.py
from django.db.models import Prefetch, Sum

def list_invoices_for_customer_qs(customer_id):
    return (
        Invoice.objects
        .filter(customer_id=customer_id)
        .select_related("customer")
        .prefetch_related(Prefetch("lines", queryset=InvoiceLine.objects.select_related("product")))
        .annotate(total=Sum("lines__amount"))
        .order_by("-created_at")
    )

def get_customer_for_update(customer_id):
    return Customer.objects.select_for_update().get(id=customer_id)
```

**Serializer tip:** Avoid heavy `SerializerMethodField` when the data can be annotated.

---

## 8) Pagination, Filtering, Ordering

* Default to **CursorPagination** (stable ordering, good for infinite scroll).
* Provide `ordering` with a **whitelist** only.
* Use `django-filter` for robust filtering.

```python
# common/pagination.py
from rest_framework.pagination import CursorPagination
class DefaultCursorPagination(CursorPagination):
    page_size = 50
    ordering = "-created_at"

REST_FRAMEWORK.update({
    "DEFAULT_PAGINATION_CLASS": "common.pagination.DefaultCursorPagination",
    "PAGE_SIZE": 50,
    "DEFAULT_FILTER_BACKENDS": [
        "django_filters.rest_framework.DjangoFilterBackend",
        "rest_framework.filters.OrderingFilter",
    ],
})
```

```python
# apps/billing/api/v1/filters.py
import django_filters as df
class InvoiceFilter(df.FilterSet):
    created_from = df.DateTimeFilter(field_name="created_at", lookup_expr="gte")
    created_to = df.DateTimeFilter(field_name="created_at", lookup_expr="lte")
    status = df.CharFilter(lookup_expr="iexact")
    class Meta:
        model = Invoice
        fields = ["status", "created_from", "created_to"]
```

---

## 9) Caching & Conditional Requests

* Use **ETag** or **Last-Modified** for GETs.
* Layered caching: per‑view (`cache_page`), template‑less DRF responses, and low‑level cache (Redis) for expensive selectors.

```python
# views.py
from django.utils.decorators import method_decorator
from django.views.decorators.cache import cache_page

@method_decorator(cache_page(60*5), name="get")
class ProductListView(ListAPIView):
    queryset = Product.objects.all()
    serializer_class = ProductOut
```

```python
# Conditional GET helper
from django.utils.http import http_date
from django.utils.timezone import now
from rest_framework.response import Response

def conditional_last_modified(dt, data):
    response = Response(data)
    response["Last-Modified"] = http_date(dt.timestamp())
    return response
```

---

## 10) Idempotency for Writes

* Accept `Idempotency-Key` header or body field for POST/PUT/PATCH.
* Store a short‑lived record mapping the key + request fingerprint to the resulting Response/body.

```python
# common/middleware.py
from django.utils.deprecation import MiddlewareMixin
from django.core.cache import cache
import hashlib

class IdempotencyMiddleware(MiddlewareMixin):
    WINDOW_SECONDS = 6 * 60 * 60
    def process_request(self, request):
        key = request.headers.get("Idempotency-Key")
        if not key or request.method in ("GET", "DELETE"):
            return None
        h = hashlib.sha256(f"{key}:{request.path}".encode()).hexdigest()
        cached = cache.get(h)
        if cached:
            from django.http import JsonResponse
            return JsonResponse(cached["body"], status=cached["status"])  # served early
        request._idem_cache_key = h

    def process_response(self, request, response):
        if getattr(request, "_idem_cache_key", None):
            cache.set(request._idem_cache_key, {"status": response.status_code, "body": getattr(response, 'data', {})}, self.WINDOW_SECONDS)
        return response
```

---

## 11) Transactions & Concurrency

* Put multi‑write business logic in **services** with `@transaction.atomic`.
* Use `select_for_update()` on hot rows; keep transactions short.
* Handle unique‑constraint races; prefer `get_or_create` with retries.

---

## 12) Auth, Permissions, and Rate Limiting

* JWT or session auth; short‑lived access tokens, long‑lived refresh, rotate on use.
* Fine‑grained **object‑level** permissions where relevant.
* DRF throttling for public endpoints; sensible 429 payload.

```python
REST_FRAMEWORK.update({
    "DEFAULT_AUTHENTICATION_CLASSES": [
        "rest_framework_simplejwt.authentication.JWTAuthentication",
    ],
    "DEFAULT_THROTTLE_CLASSES": [
        "rest_framework.throttling.AnonRateThrottle",
        "rest_framework.throttling.UserRateThrottle",
    ],
    "DEFAULT_THROTTLE_RATES": {"anon": "60/min", "user": "600/min"},
})
```

---

## 13) Observability (Logs, Metrics, Tracing)

* Add a **request ID** (incoming `X-Request-ID` or generated) and include it in logs + responses.
* Structured JSON logging; include `path`, `method`, `status`, `duration_ms`, `db_time_ms`, `user_id`.
* Expose Prometheus metrics or OpenTelemetry traces if available.

```python
# common/middleware.py (snippet)
import time, uuid, logging
logger = logging.getLogger("api")

class RequestLogMiddleware(MiddlewareMixin):
    def process_request(self, request):
        request.request_id = request.headers.get("X-Request-ID", str(uuid.uuid4()))
        request._start = time.perf_counter()

    def process_response(self, request, response):
        duration_ms = int((time.perf_counter() - getattr(request, "_start", time.perf_counter())) * 1000)
        response["X-Request-ID"] = getattr(request, "request_id", "-")
        logger.info("api", extra={
            "request_id": getattr(request, "request_id", "-"),
            "path": getattr(request, "path", "-"),
            "method": getattr(request, "method", "-"),
            "status": getattr(response, "status_code", 0),
            "duration_ms": duration_ms,
        })
        return response
```

---

## 14) Schema & Docs (OpenAPI‑first)

* Use **drf‑spectacular**. Commit the generated schema; publish Swagger/Redoc.

```python
SPECTACULAR_SETTINGS = {
    "TITLE": "My API",
    "VERSION": "1.0.0",
    "SERVE_INCLUDE_SCHEMA": False,
}
urlpatterns += [
    path("api/schema/", SpectacularAPIView.as_view(), name="schema"),
    path("api/docs/", SpectacularRedocView.as_view(url_name="schema"), name="docs"),
]
```

* Add `x-error-codes` and examples for each endpoint.

---

## 15) Testing (pytest + DRF)

* **TDD**: write failing test from the spec; implement; refactor.
* Use `pytest-django`, `factory_boy`, and `freezegun`.

```python
# tests/api/test_create_charge.py
import pytest
from rest_framework.test import APIClient

@pytest.mark.django_db
def test_create_charge_happy_path(customer_factory):
    c = APIClient()
    customer = customer_factory(balance="20.00")
    res = c.post("/api/v1/charges/", {"customer_id": str(customer.id), "amount": "12.50"}, format="json")
    assert res.status_code == 201
    assert res.json()["data"]["total"] == "12.50"

@pytest.mark.django_db
def test_create_charge_insufficient_funds(customer_factory):
    c = APIClient()
    customer = customer_factory(balance="2.00")
    res = c.post("/api/v1/charges/", {"customer_id": str(customer.id), "amount": "12.50"}, format="json")
    assert res.status_code == 409
    body = res.json()
    assert body["error"]["code"] == "billing/insufficient_funds"
```

---

## 16) Data & Migrations

* Immutable migrations; no editing after merge.
* Backfill via **RunPython** operations; guard long‑running migrations (disable triggers, batch).
* Add DB indexes for high‑cardinality filters; use `conditional_unique_together` via `UniqueConstraint(condition=…)` where applicable.

```python
class Meta:
    constraints = [
        models.UniqueConstraint(
            fields=["customer", "idempotency_key"],
            name="uniq_customer_idemkey",
            condition=~models.Q(idempotency_key=""),
        )
    ]
```

---

## 17) Security Checklist

* HTTPS only; `SECURE_` settings on; HSTS enabled.
* CSRF where relevant; narrow CORS origins.
* Validate all inputs; limit payload size; set sensible timeouts.
* Do not leak internal fields; whitelist serializer fields explicitly.
* Use `permissions.IsAuthenticated` by default; override case‑by‑case.

---

## 18) Performance Playbook (When Slow)

1. Verify with metrics (P95/P99, DB time vs app time).
2. Inspect SQL (`django-debug-toolbar` locally, `connection.queries` sampling).
3. Fix N+1 (`select_related/prefetch_related`).
4. Push work to DB (annotate/aggregate) or to async (Celery) if non‑blocking.
5. Add appropriate indexes; avoid wildcards and functions on indexed columns.
6. Consider caching (per‑view or low‑level) with sensible TTL and cache‑key strategy.
7. Switch to **cursor pagination** for large lists; reduce serializer work (trim fields, avoid deep nesting).

---

## 19) Content Negotiation & Naming

* JSON only unless a real use case exists for others.
* **snake\_case** for JSON keys to match Python (or adopt camelCase globally if mandated; be consistent!).
* Use ISO‑8601 UTC datetimes; money as strings to preserve precision, or integer minor units.

---

## 20) Deprecation Policy

* Mark endpoints as `deprecated: true` in OpenAPI; provide replacement and sunset date.
* Emit `Deprecation` and `Sunset` headers; log usage to plan removals.

---

## 21) Example Endpoint End‑to‑End (List Invoices)

```python
# apps/billing/api/v1/views.py
from rest_framework.generics import ListAPIView
from .serializers import InvoiceOut
from .filters import InvoiceFilter
from ...selectors import list_invoices_for_customer_qs

class InvoiceListView(ListAPIView):
    serializer_class = InvoiceOut
    filterset_class = InvoiceFilter

    def get_queryset(self):
        return list_invoices_for_customer_qs(self.kwargs["customer_id"])  # already optimised
```

```python
# apps/billing/api/v1/serializers.py
class InvoiceLineOut(serializers.Serializer):
    product_name = serializers.CharField(source="product.name")
    amount = serializers.DecimalField(max_digits=12, decimal_places=2)

class InvoiceOut(serializers.Serializer):
    id = serializers.UUIDField()
    created_at = serializers.DateTimeField()
    total = serializers.DecimalField(max_digits=12, decimal_places=2)
    lines = InvoiceLineOut(many=True)
```

---

## 22) Release Readiness Checklist

*

---

### Appendix A: Useful Settings

```python
REST_FRAMEWORK.update({
    "DEFAULT_SCHEMA_CLASS": "drf_spectacular.openapi.AutoSchema",
    "DEFAULT_PERMISSION_CLASSES": ["rest_framework.permissions.IsAuthenticated"],
    "DATETIME_FORMAT": "%Y-%m-%dT%H:%M:%SZ",  # UTC
})
```

### Appendix B: Error Code Conventions

* Namespace with domain + slug: `billing/insufficient_funds`, `auth/invalid_token`.
* Keep stable; document in OpenAPI `x-error-codes`.

---

> Adopt, adapt, improve. Keep this document living alongside the codebase and the OpenAPI spec.
