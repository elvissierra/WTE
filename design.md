# WTE (What To Eat) — System Design & Architecture

## How to use this document
This file is a **reference** for WTE’s architecture. It is intentionally concise:
- **Sections 3–4**: system shape + principles (what must remain true)
- **Sections 5–7**: modules, data model, and API contracts (what to build)
- **Sections 8–10**: decisioning + caching/integrations (how it works)
- **Sections 11–13**: security/observability/testing (how it stays reliable)

If you change product requirements, update **Section 16** first.

## 1. Purpose
WTE helps users decide what to eat (breakfast/lunch/dinner/snacks) by combining:
- A short onboarding questionnaire that builds a **Taste Profile** (preferences + constraints)
- Context signals (time of day, location, travel time, budget)
- Restaurant discovery via **Google Maps Platform / Places**
- A decisioning engine that returns a small, high-confidence shortlist with explanations
- Optional handoff to delivery/pickup providers (initially deep links; partner APIs later)

Mobile-first is a primary requirement: the core value must be delivered in under ~10 seconds of interaction.

## 2. Non-goals (initially)
- In-app checkout/ordering for Uber Eats / Grubhub (typically requires partner programs). MVP uses link-outs.
- Guaranteed dietary compliance from third-party data sources. We will support **strict user-provided allergy filtering** plus **explicit disclaimers** and conservative labeling.
- Heavy ML/embedding-based recommenders. Start deterministic and evolve using interaction events.

## 3. High-level architecture

### 3.1 Components
- **Mobile App (Mobile-first UI)** (Vue 3 + TypeScript)
  - **PWA** for fast iteration and offline-friendly onboarding
  - **Capacitor** wrapper for App Store / Play Store distribution (same codebase)
- **API Service** (FastAPI)
  - Auth, profile, questionnaire, decisioning, integrations proxy
  - Email auth + session management (production-ready from day 1)
- **Decisioning Engine** (Python module inside API initially)
  - Filters + scoring + explanation generation
- **PostgreSQL**
  - User profile, taste profile, interaction events, favorites
- **Redis** (recommended)
  - Cache + rate limits + short-lived tokens (protect quotas and cost)
- **External APIs**
  - Google Places / Maps / Routes (travel time)
  - Delivery providers via link-outs initially

### 3.2 Deployment topology (Docker/Compose)
- `api` (FastAPI + decisioning)
- `db` (PostgreSQL)
- `redis` (cache + rate limiting)

Notes:
- In production: serve the SPA via CDN or `web` (Nginx). Locally: `web` is optional.

```
         ┌────────────────────────────┐
         │     Vue 3 Mobile UI         │
         │  (PWA / Capacitor wrapper)  │
         └──────────────┬─────────────┘
                        │ HTTPS
                        v
               ┌─────────────────┐
               │  FastAPI (API)  │
               │  Auth + Decide  │
               └───────┬─────────┘
                       │
         ┌─────────────┼─────────────┐
         v             v             v
   ┌─────────┐   ┌──────────┐   ┌────────────────┐
   │Postgres  │   │  Redis   │   │ Google Places   │
   │profiles  │   │cache/rl  │   │ + Routes/Maps   │
   └─────────┘   └──────────┘   └────────────────┘

```

## 4. Key design principles
1. **Decisioning separated from integrations**: recommendation quality must not depend on ordering partnerships.
2. **API as the policy enforcement point**: caching, quotas, and key protection happen server-side.
3. **Explainability**: every recommendation returns a compact explanation (trust + debug).
4. **Cost control by design**: restrict Places details calls to the top N candidates.
5. **Mobile-first performance**: minimize payload size, prefetch only what is needed, offline-safe profile.
6. **Safety-first constraints**: allergy filters are treated as hard constraints; unknowns never get a “safe” label.
7. **Roadmap-compatible domain model**: design today for restaurants, but keep interfaces clean for recipes/grocery later.

## 5. Core domains & modules

### 5.1 Domain modules (backend)
- `app/auth/` — session/JWT, CSRF (if cookie auth), device tokens (future)
- `app/users/` — user accounts, profile
- `app/taste/` — questionnaire, taste profile, weight normalization
- `app/decide/` — candidate generation, filters, scoring, explanations
- `app/integrations/google/` — Places/Routes client, caching, retry, quota guards
- `app/integrations/providers/` — link-out builders for UberEats/Grubhub/etc.
- `app/events/` — interaction events capture + rollups

### 5.2 Frontend modules (Vue 3)
- `src/views/Onboarding/` — questionnaire wizard
- `src/views/Decide/` — meal selection, constraint toggles, results
- `src/views/Map/` — map + list hybrid view
- `src/stores/` — Pinia stores (auth, profile, decide state)
- `src/services/api/` — typed API client
- `src/components/` — reusable UI (chips, sliders, cards)

## 6. Data model (PostgreSQL)

### 6.0 Key rules
- Persist **only IDs** for external entities (e.g., Google `place_id`). Cache metadata.
- Store location in events as **coarse area tokens** (geohash) when possible.
- Allergy strict mode requires **explicit disclaimer acknowledgement** before results.

### 6.1 Tables (MVP)
**users**
- `id (uuid)`
- `email` (unique)
- `created_at`

**taste_profile** (1:1 with user)
- `user_id (uuid pk/fk)`
- `dietary_rules (jsonb)`
- `allergens_avoids (jsonb)`
- `allergy_strict_mode (boolean)` (default true)
- `allergy_disclaimer_ack_at (timestamptz)`
- `budget_tier (text)` (cheap|moderate|expensive)
- `max_travel_minutes (int)`
- `travel_mode (text)` (drive|walk)
- `flavor_prefs (jsonb)` (sweet_vs_savory, spice_level, healthy_bias)
- `cuisine_likes (text[])`
- `cuisine_dislikes (text[])`
- `exploration_level (int)`
- `updated_at`

**preference_weights** (optional to separate, otherwise embed in taste_profile)
- `user_id (uuid pk/fk)`
- `weights (jsonb)`
- `updated_at`

**favorites**
- `id (uuid)`
- `user_id (uuid)`
- `place_id (text)` (Google Place ID)
- `label (text)` (optional)
- `created_at`

**interaction_events**
- `id (uuid)`
- `user_id (uuid)`
- `event_type (text)` (shown/clicked/dismissed/reroll/chosen/favorited)
- `event_reason (text)` (e.g., too_far, too_expensive, allergy_risk, not_in_mood)
- `meal_type (text)`
- `place_id (text)`
- `context (jsonb)` (geohash_area, mode, budget_tier, timestamp_local)
- `created_at`

### 6.2 Notes (practical)
- Cache Place Details in Redis; do not store full place payloads in Postgres.
- Events are append-only; use rollups later if needed.
- Keep all allergy-related decisions conservative (unknown → excluded in strict mode).

## 7. API contract (initial)

### 7.0 Core endpoints (scan)
- Auth: `/v1/auth/register`, `/v1/auth/verify`, `/v1/auth/login`, `/v1/auth/logout`
- Profile: `/v1/me`, `/v1/taste-profile`
- Decision: `/v1/decide`
- Events: `/v1/events`

### 7.1 Auth/Profile (Email-first)
- `POST /v1/auth/register` → create user, send verification email
- `POST /v1/auth/verify` → verify email token
- `POST /v1/auth/login` → establish session (cookie-based preferred for mobile web)
- `POST /v1/auth/logout`
- `GET /v1/me` → user + taste profile summary

Notes:
- Prefer **httpOnly cookie sessions** (access/refresh) for the PWA + Capacitor webview.
- If cookie sessions are used, add CSRF double-submit for state-changing endpoints.

### 7.2 Questionnaire
- `GET /v1/questionnaire` → questions + options (versioned)
- `POST /v1/taste-profile` → persist answers, compute weights

### 7.3 Decisioning
- `POST /v1/decide`
  - Request:
    - `meal_type` (breakfast|lunch|dinner|snack)
    - `lat`, `lng`
    - `mode` (pickup|delivery) (user-selected)
    - `constraints` (budget_tier override, max_travel_minutes override, dietary overrides)
    - `reroll_token` (optional)
  - Response:
    - `recommendation` (single best)
    - `alternates[]` (3–6)
    - each item: `place_id`, `name`, `distance_minutes`, `price_level`, `rating`, `reasons[]`, `actions{maps_url, phone, website, order_links}`

### 7.4 Events
- `POST /v1/events` → batch events from client

## 8. Decisioning engine (filters + scoring)

### 8.1 Candidate generation
1. Use Google Places to fetch candidates based on:
   - meal_type keywords (e.g., breakfast → bakery, cafe, breakfast)
   - cuisine likes (if present)
   - open now
2. Limit candidate count (e.g., 20–40). Do not request full details for all.

### 8.2 Hard filters
- open now (or open within window)
- distance <= tolerance
- budget <= max (heuristic using price level)
- allergy strict mode: exclude candidates that are unknown/insufficiently described for the user’s declared allergens (conservative behavior)
- dietary rules: best-effort filtering; never label a candidate “safe” unless the data is explicit

### 8.3 Scoring (0–100)
Example weights (tunable):
- cuisine match (0–30)
- travel time fit (0–20)
- price fit (0–15)
- quality proxy rating/review_count (0–15)
- novelty (−10 to +10)
- meal suitability (0–10)

Return **reasons** derived from the top scoring components (e.g., "Open now", "12 min away", "Matches Mexican", "Within $15", "You prefer savory lunches").

### 8.4 Learning
- Apply small weight deltas from events:
  - dismiss reason = too far → increase distance penalty
  - dismiss reason = too expensive → increase price penalty
  - chosen/favorite → boost cuisine/place affinity
- Periodically normalize weights to avoid drift.

## 9. Google API usage strategy (cost + reliability)

### 9.1 Caching
- Cache Nearby/Text Search results by `(geohash, query, meal_type)` for short TTL (e.g., 10–30 min)
- Cache Place Details by `place_id` for moderate TTL (e.g., 6–24 hours)

#### Cache keys (recommended)
- Search results: `places:search:{geohash}:{meal_type}:{query}:{open_now}` (TTL 10–30m)
- Place details: `places:details:{place_id}` (TTL 6–24h)
- Rate limits: `rl:{user_id}:{route}:{window}`

### 9.2 Call discipline
- Search → score using lightweight fields
- Fetch Place Details only for top N (e.g., 5–8)

### 9.3 Quotas, rate limiting, and fallbacks
- Enforce per-user and per-IP rate limits (Redis) on `/decide` and Google-proxy calls.
- Prefer cache-first behavior; on Google errors, return cached results or a smaller shortlist.
- Track cache hit rate and external API error rate (observability).

## 10. Delivery provider integration strategy

### 10.1 MVP (link-out)
- Provide provider buttons that deep link to provider search or restaurant page when possible.
- Store provider preference per user (UberEats vs Grubhub vs none).
- Delivery vs pickup is user-selected per decision; do not force one path.

### 10.2 Later (partner APIs)
- Introduce a provider interface:
  - `search_restaurant(place_id|name|address)`
  - `get_menu(restaurant_id)`
  - `create_order(...)`
- Keep provider logic isolated so the core decision engine is unaffected.

## 11. Security & privacy
- Store API keys server-side only.
- If using cookie auth: httpOnly + SameSite + CSRF double-submit.
- Location privacy:
  - do not store raw lat/lng unless necessary
  - store coarse geohash/area tokens in events
- Audit logs for auth/profile changes (later)

## 12. Observability
- Structured logging (JSON)
- Request IDs/correlation IDs
- Error tracking (Sentry or equivalent)
- Basic metrics: p95 latency for `/decide`, external API error rate, cache hit rate

## 13. Testing strategy
- Unit tests: scoring, filters, weight updates
- Integration tests: `/decide` with mocked Google client
- Contract tests: OpenAPI schema snapshots
- Frontend: minimal flow tests (onboarding → decide → reroll)

## 14. Repo structure (suggested)

```
WTE/
  backend/
    app/
      main.py
      auth/
      users/
      taste/
      decide/
      integrations/
        google/
        providers/
      events/
    alembic/
    tests/
    Dockerfile
  frontend/
    src/
      views/
      components/
      stores/
      services/
    Dockerfile
  docker-compose.yml
  design.md
```

## 15. MVP delivery plan (first shippable slice)
1. Email auth (register/verify/login) + questionnaire → taste profile (with allergy disclaimer ack)
2. `/decide` returns top 5 with explanations + pickup/delivery selection
3. Map/list view + open-in-maps + provider link-outs
4. Events capture (reroll/dismiss/chosen) + Redis cache/rate limits

## 16. Confirmed product decisions
- Platform: **PWA + Capacitor** (single codebase; mobile-first)
- Auth: **Email login day 1** (production-ready)
- Geography: **US only** (initial)
- Safety: **Allergy-level strict filtering + explicit disclaimers** (ack required)
- Scope: **Restaurants first**, with a clean path to **recipes/grocery** expansion
- Fulfillment: user chooses **pickup or delivery** per decision
- Budget: **cheap/moderate/expensive** tiers (no dollar ranges in MVP)

## 17. Planned expansion (post-MVP)
### 17.1 Recipes and grocery
When expanding beyond restaurants:
- Add a `food_sources` module with providers such as recipes APIs and grocery retailers.
- Extend the decision interface to support multiple candidate types:
  - `restaurant` (Google Place ID)
  - `recipe` (recipe provider ID)
  - `grocery` (retailer SKU/list)
- Introduce a unified response model and UI cards per type.

### 17.2 Safety posture for non-restaurant sources
- Keep allergy strict mode semantics consistent: if ingredients are incomplete/unknown, do not recommend under strict mode.
- Require a separate disclaimer acknowledgement for recipes/grocery if needed.

---

## Appendix A — Example TasteProfile JSON (MVP)

```json
{
  "dietary_rules": ["vegetarian"],
  "avoids": ["mushrooms", "shellfish"],
  "budget_tier": "moderate",
  "travel": {"mode": "drive", "max_minutes": 15},
  "flavor": {"sweet_vs_savory": 0.7, "spice_level": 2, "healthy_bias": 0.6},
  "cuisine_likes": ["mexican", "thai", "mediterranean"],
  "cuisine_dislikes": ["seafood"],
  "exploration_level": 3,
  "allergy_strict_mode": true
}
```

## Appendix B — Example `/decide` response (MVP)

```json
{
  "recommendation": {
    "place_id": "abc123",
    "name": "Taqueria X",
    "distance_minutes": 12,
    "price_level": 2,
    "rating": 4.6,
    "reasons": ["Open now", "12 min away", "Matches Mexican", "Matches your budget tier"],
    "actions": {
      "maps_url": "...",
      "website": "...",
      "phone": "...",
      "order_links": {
        "ubereats": "...",
        "grubhub": "..."
      }
    }
  },
  "alternates": []
}
```