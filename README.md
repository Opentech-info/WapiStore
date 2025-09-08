# Full MVP Specification + Complete Schemas — **Kariakoo Product-Locator & Navigation App**

Below is a complete, production-minded MVP plan with full database schema, Django model definitions, API endpoints, request/response contracts, Celery/Redis tasks, frontend page/component list and state shapes, initial seed data plan, indexes, and deployment notes.

---

# 1 — MVP Scope (what we build now)

Core value: user types a product name and finds *hotspots/shops* in Kariakoo with map + navigation and ability to add missing shops.

**MVP features**

1. Product search (Swahili/English) → ranked hotspots list + map.
2. Hotspot & Shop models + import from OSM (GeoJSON).
3. Map view with cluster markers and single hotspot detail.
4. User registration via phone OTP (basic).
5. Crowdsourced "Add Shop / Submit Hotspot" (pending moderation).
6. Basic admin via Django admin to approve submissions, manage products/areas.
7. Simple ranking: proximity + shop\_count + verification + recency.
8. Offline caching skeleton (frontend: store last searches).
9. Celery + Redis for async tasks: indexing, thumbnailing, submission auto-check.
10. Optional Google Places fallback proxy endpoint (uses API key, rate-limits, caches results).

---

# 2 — Database (Postgres + PostGIS) — Full Schema (Django models)

Below are Django model classes (concise). Use `django.contrib.gis.db.models` for geospatial fields.

```python
# apps/products/models.py
from django.db import models

class Category(models.Model):
    name = models.CharField(max_length=128, unique=True)  # e.g., "Kiatu"
    slug = models.SlugField(max_length=128, unique=True)

class Product(models.Model):
    canonical_name = models.CharField(max_length=200, unique=True)
    aliases = models.JSONField(default=list)   # ["kiat","shoe","sneaker"]
    category = models.ForeignKey(Category, on_delete=models.PROTECT, related_name="products")
    created_at = models.DateTimeField(auto_now_add=True)
    updated_at = models.DateTimeField(auto_now=True)
```

```python
# apps/locations/models.py
from django.contrib.gis.db import models as gis_models
from django.db import models

class Area(models.Model):
    name = models.CharField(max_length=200)                # e.g., "Kariakoo Sokoni"
    slug = models.SlugField(max_length=200, unique=True)
    polygon = gis_models.PolygonField(null=True, blank=True)  # optional area polygon
    center = gis_models.PointField(null=True, blank=True)     # centroid

class Hotspot(models.Model):
    HOTSPOT_TYPES = (("cluster","cluster"), ("shop","shop"), ("market","market"))
    name = models.CharField(max_length=255, null=True, blank=True)
    area = models.ForeignKey(Area, null=True, blank=True, on_delete=models.SET_NULL, related_name="hotspots")
    location = gis_models.PointField()  # PostGIS point
    type = models.CharField(max_length=16, choices=HOTSPOT_TYPES, default="cluster")
    tags = models.JSONField(default=list)     # ["shoes", "wholesale"]
    verified = models.BooleanField(default=False)
    confidence = models.FloatField(default=0.0)  # 0..1
    created_at = models.DateTimeField(auto_now_add=True)
    updated_at = models.DateTimeField(auto_now=True)

    class Meta:
        indexes = [
            gis_models.Index(fields=['location'], name='hotspot_location_gist', db_tablespace='pg_default'),
        ]
```

```python
# apps/locations/models.py (continued)
class Shop(models.Model):
    hotspot = models.ForeignKey(Hotspot, on_delete=models.CASCADE, related_name="shops")
    name = models.CharField(max_length=255, null=True, blank=True)
    phone = models.CharField(max_length=64, null=True, blank=True)
    owner = models.ForeignKey('users.User', null=True, blank=True, on_delete=models.SET_NULL, related_name='shops')
    location = gis_models.PointField()  # exact shop location
    photos = models.JSONField(default=list)  # [s3_url1, s3_url2]
    verified = models.BooleanField(default=False)
    created_at = models.DateTimeField(auto_now_add=True)
    updated_at = models.DateTimeField(auto_now=True)
```

```python
# apps/products/models.py (continued)
class Listing(models.Model):
    AVAIL_CHOICES = (("in_stock","in_stock"),("low","low"),("unknown","unknown"))
    shop = models.ForeignKey('locations.Shop', on_delete=models.CASCADE, related_name='listings')
    product = models.ForeignKey(Product, on_delete=models.PROTECT, related_name='listings')
    price = models.DecimalField(max_digits=12, decimal_places=2, null=True, blank=True)
    availability_hint = models.CharField(max_length=16, choices=AVAIL_CHOICES, default="unknown")
    last_seen = models.DateTimeField(auto_now=True)
```

```python
# apps/users/models.py
from django.contrib.auth.models import AbstractUser
from django.db import models

class User(AbstractUser):
    phone = models.CharField(max_length=32, unique=True)
    lang_pref = models.CharField(max_length=8, default='sw')  # 'sw' or 'en'
    reputation_score = models.FloatField(default=0.0)
    # no email required for MVP; username set to phone or auto
```

```python
# apps/submissions/models.py
from django.db import models

class Submission(models.Model):
    STATUS = (("pending","pending"),("approved","approved"),("rejected","rejected"))
    submitter = models.ForeignKey('users.User', null=True, blank=True, on_delete=models.SET_NULL)
    payload = models.JSONField()  # raw submission payload (shop/hotspot fields)
    status = models.CharField(max_length=16, choices=STATUS, default="pending")
    reviewed_by = models.ForeignKey('users.User', null=True, blank=True, related_name='reviews', on_delete=models.SET_NULL)
    review_notes = models.TextField(null=True, blank=True)
    created_at = models.DateTimeField(auto_now_add=True)
```

```python
# apps/analytics/models.py
class Visit(models.Model):
    user = models.ForeignKey('users.User', null=True, blank=True, on_delete=models.SET_NULL)
    hotspot = models.ForeignKey(Hotspot, on_delete=models.CASCADE)
    arrived_at = models.DateTimeField(auto_now_add=True)
    duration_seconds = models.IntegerField(null=True, blank=True)
```

**Indexes & DB tuning**

* GiST index on `Hotspot.location` and `Shop.location`.
* `pg_trgm` trigram index on `Product.canonical_name` and `Product.aliases` text for fuzzy search.
* Partial index on `Hotspot` where `verified = True`.

---

# 3 — API Endpoints (Django DRF) — Full Contracts

All endpoints are under `/api/v1/`. Authentication uses JWT (simplejwt).

### Auth (OTP)

* `POST /api/v1/auth/otp-request/`

  * Body: `{ "phone":"+2557xxxxxxxx" }`
  * Response: `{ "detail":"otp_sent" }`
* `POST /api/v1/auth/otp-verify/`

  * Body: `{ "phone":"+2557xxx", "otp":"123456" }`
  * Response: `{ "access":"...", "refresh":"...", "user": { id, phone, lang_pref } }`

### Search & Discovery

* `POST /api/v1/search/`

  * Body:

    ```json
    {
      "query":"kiatu",
      "lat": -6.8208,
      "lng": 39.2721,
      "radius_m": 2000,
      "limit": 20,
      "filters": { "verified": true }
    }
    ```
  * Response:

    ```json
    {
      "query":"kiatu",
      "results":[
        {
          "hotspot_id": 1,
          "name":"Msimbazi Shoe Market",
          "type":"cluster",
          "lat": -6.8208,
          "lng": 39.2721,
          "distance_m": 420,
          "shop_count": 28,
          "score": 0.92,
          "snippet":"Shoe wholesalers & retailers"
        }
      ],
      "meta": { "took_ms": 23 }
    }
    ```

* `GET /api/v1/hotspots/{id}/`

  * Response: hotspot detail + shops + listings

* `GET /api/v1/shops/{id}/`

  * Response: shop detail, listings, photos, contact

### Submissions

* `POST /api/v1/submissions/` (any user or anonymous with captcha)

  * Body: `{ "type":"shop", "payload": { "name":"New Shop", "product_tags":["kiatu"], "lat":..., "lng":..., "photos": [] } }`
  * Response: `{ "submission_id": 42, "status": "pending" }`
* `GET /api/v1/submissions/?status=pending` (admin)
* `POST /api/v1/submissions/{id}/review/` (admin)

  * Body: `{ "action":"approve", "notes":"Verified by admin" }`

### Listings & Shop Management (vendor)

* `POST /api/v1/shops/` (auth vendor)

  * Body: `{ "name":"My Shop", "lat":..., "lng":..., "phone": "..." }`
  * Response: created shop
* `POST /api/v1/listings/` (create/update listing)

  * Body: `{ "shop_id": 10, "product_id": 3, "price": 12000, "availability_hint": "in_stock" }`

### Analytics

* `POST /api/v1/events/visit/` — record arrival (from frontend geofence)

  * Body: `{ "hotspot_id": 123, "user_id": 12, "duration_seconds": 120 }`
  * Response: `{ "ok": true }`

### Admin & Health

* `GET /health/` → `{ "status":"ok", "db": "ok" }`
* `GET /api/docs/` → OpenAPI docs

---

# 4 — Search Implementation Notes (ranking + query)

**Normalization**

* lowercasing, diacritics removal, tokenization.
* Expand aliases: map user tokens to `Product.aliases` before DB query.

**Query Strategy**

1. Resolve product candidate(s) (exact or fuzzy) — using `pg_trgm` similarity threshold.
2. Use PostGIS `ST_DWithin` or bounding-box to pre-filter hotspots within `radius_m`.
3. Compute distance via `ST_DistanceSphere` -> distance\_m.
4. Compute `shop_count` via aggregated query.
5. Score formula (start with):
   `score = 0.45 * proximity_score + 0.25 * density_score + 0.15 * verified_score + 0.15 * recency_score`
   where `proximity_score = 1 / (1 + distance_km)`, `density_score = log(1+shop_count)`, `verified_score` 1 or 0.5, `recency` derived from `last_seen`.

**Example SQL (hotspots near user filtered by product)**

```sql
WITH matched_hotspots AS (
  SELECT h.id, h.name, ST_X(h.location) AS lng, ST_Y(h.location) AS lat,
         ST_DistanceSphere(ST_MakePoint(%(lng)s,%(lat)s), h.location) AS distance_m,
         (SELECT COUNT(*) FROM shops s WHERE s.hotspot_id = h.id) AS shop_count,
         h.verified, h.confidence
  FROM locations_hotspot h
  JOIN locations_hotspot_products hp ON hp.hotspot_id = h.id
  JOIN products_product p ON p.id = hp.product_id
  WHERE p.canonical_name = %(product)s
    AND ST_DWithin(h.location, ST_MakePoint(%(lng)s,%(lat)s)::geography, %(radius_m)s)
)
SELECT *, 
  ( (1.0/(1 + (distance_m/1000))) * 0.45
  + LOG(1 + shop_count) * 0.25
  + (CASE WHEN verified THEN 1.0 ELSE 0.5 END) * 0.15
  + confidence * 0.15
  ) as score
FROM matched_hotspots
ORDER BY score DESC
LIMIT %(limit)s;
```

---

# 5 — Celery Tasks & Redis Usage (MVP)

**Redis**: broker + result backend for Celery, and short-term cache for throttling and Google fallback.

**Celery Tasks**

* `tasks.index_submission(submission_id)` — runs auto-check (duplicate detection) and optionally auto-approve low-confidence items.
* `tasks.recalc_hotspot_confidence(hotspot_id)` — recalc based on shops and verification.
* `tasks.fetch_google_places_and_cache(query, bbox)` — calls Google Places, stores results in DB/cache for TTL.
* `tasks.process_uploaded_image(image_id)` — generate thumbnails, store S3 urls.
* `tasks.daily_aggregate_analytics()` — aggregate top queries, popular hotspots.

**Redis usage**

* Cache Google Places responses keyed by `places:q:<normalized_query>:<bbox_hash>` with TTL \~24h.
* Rate-limiting counters for OTP requests: `otp:requests:<phone>`.

---

# 6 — Frontend (React) — MVP Pages, Components & State Shape

## Pages

* `Home` — search bar + recent searches + suggestions.
* `SearchResults` — map + list view toggle; results sorted by score; filters.
* `HotspotDetail` — hotspot info, shops list, "navigate" button.
* `SubmitHotspot` — add shop/hotspot form (photo upload, tags).
* `Profile` — user profile and submissions history.
* `Login` — phone OTP flow.

## Key Components

* `SearchBar` — debounced input, shows autocomplete (calls `/api/v1/autocomplete`).
* `MapView` — displays clusters; uses `supercluster` client-side if needed; integrates with Leaflet or Mapbox.
* `ResultList` — scrollable list of hotspots (distance, shop\_count, score).
* `ShopCard` — shop details, call button.
* `SubmissionForm` — form to add shop/hotspot (capture GPS or map pin).
* `OfflineCacheManager` — saves last searches to IndexedDB.

## Frontend State (Redux / React Query)

* `auth`: `{ user: null|object, tokens: {access, refresh} }`
* `search`: `{ query, results: [], loading, lastQueryAt }`
* `map`: `{ center: {lat,lng}, zoom, selectedHotspotId }`
* `submissions`: `{ pending: [], status: 'idle' }`
* `ui`: `{ lang: 'sw'|'en', theme:'light'|'dark' }`

## API consumption pattern

* Use **React Query** for `/search` POST (caching, retries).
* Use **localStorage/IndexedDB** to store last 50 searches & hydrated when offline.

---

# 7 — Seed Data & Imports (MVP)

**Seed steps**

1. Extract OSM shops via Overpass (bounding box for Kariakoo). Save `kariakoo_shops.geojson`.
2. Use script `scripts/load_hotspots.py` to:

   * Parse GeoJSON.
   * For each feature: create or update `Hotspot` and `Shop` (if tags.name exists create Shop under Hotspot).
   * Map OSM shop tags to `tags` field and `shop_type`.
3. Seed core `Product` rows: `kiatu, tairi, vyombo vya ndani, jinsi` with aliases.
4. Seed `Area` row for `Kariakoo` with polygon (optional).

**Sample CSV for products**

```
canonical_name,aliases,category
kiatu,"['kiat','shoe','sneaker']","Kiatu"
tairi,"['tyre','tire','reifen']","Tairi"
```

**Script outline (Python)**

```python
import json
from django.contrib.gis.geos import Point
from locations.models import Hotspot, Shop, Area
with open('kariakoo_shops.geojson') as f:
    gj = json.load(f)
for feat in gj['features']:
    props = feat.get('properties', {})
    geom = feat.get('geometry')
    lon, lat = geom['coordinates']
    hs, created = Hotspot.objects.get_or_create(location=Point(lon,lat,srid=4326), defaults={'name': props.get('name')})
    if props.get('name'):
        Shop.objects.create(hotspot=hs, name=props.get('name'), location=Point(lon,lat,srid=4326), phone=props.get('phone'))
```

---

# 8 — Admin & Moderation Flow

* New submissions appear in `Submission` model with `status='pending'`.
* Admin dashboard (Django admin) shows submissions list with `approve/reject` actions.
* Approving either:

  * Creates `Hotspot`/`Shop` and sets status to `approved`, or
  * Associates submission with existing hotspot (duplicates).
* Auto-check Celery task can flag obvious duplicates or auto-approve trusted users.

---

# 9 — Security & Privacy (MVP)

* Use HTTPS/TLS.
* JWT tokens via `django-rest-framework-simplejwt`. Short-lived access tokens, refresh token rotation optional.
* Rate limit OTP endpoints and search endpoint per IP/phone.
* Phone numbers: store hashed if not required to call; but for OTP use encrypted field or secure vault.
* Privacy policy page, and means for users to delete their submissions/account.

---

# 10 — Dev & Deployment (minimal)

* Use `docker-compose.yml` for dev with services: `web` (Django + Gunicorn), `db` (PostGIS), `redis`, `worker` (Celery), `nginx` (optional), `minio` (optional S3).
* Migrate: `python manage.py migrate`
* Seed: `python manage.py loaddata products_seed.json` or run `scripts/init_db.py`.
* Start Celery: `celery -A backend worker -l info`
* Start Celery beat for scheduled tasks: `celery -A backend beat -l info`

---

# 11 — Example Minimal Django Settings (env-driven)

```python
# settings/base.py (selected)
DATABASES = {
 'default': {
   'ENGINE': 'django.contrib.gis.db.backends.postgis',
   'NAME': env('POSTGRES_DB'),
   'USER': env('POSTGRES_USER'),
   'PASSWORD': env('POSTGRES_PASSWORD'),
   'HOST': 'db',
   'PORT': 5432,
 }
}
CELERY_BROKER_URL = env('CELERY_BROKER_URL', default='redis://redis:6379/0')
GOOGLE_API_KEY = env('GOOGLE_API_KEY', default='')
```

---

# 12 — Testing Plan (MVP)

* Unit tests for:

  * Product alias matching & fuzzy fallback.
  * Search endpoint scoring and distance ordering.
  * Submission creation & review flow (including Celery task test).
* Integration tests:

  * Seed import script creates hotspots & shops.
  * End-to-end search -> hotspot details.
* Frontend tests:

  * Render Search page, mock API results, ensure results sorted and map markers shown.

---

# 13 — Deliverables & Next Steps I can produce now

Pick any and I’ll generate it right away:

* ✅ Django project skeleton with these models + DRF endpoints (serializers, viewsets, search endpoint).
* ✅ `scripts/load_hotspots.py` to import GeoJSON into PostGIS.
* ✅ Celery setup and example tasks (auto-review, recalc\_confidence).
* ✅ React skeleton (Vite) with Search page + Map integration mock.
* ✅ SQL/fixture files for initial products and areas (`products_seed.json`, `areas_seed.geojson`).
* ✅ OpenAPI spec for all endpoints.

