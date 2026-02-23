# Story Map — Recipe Manager Backend

## Epic 1: Project Setup & Database

### Story 1.1 — Initialize Project

**As a** developer,
**I want** a bootstrapped backend project with a standard folder structure,
**So that** I can start building features immediately.

**Acceptance Criteria:**
- Project initialised with chosen framework (e.g., Express/NestJS, FastAPI, Spring Boot).
- Linter and formatter configured.
- `.env` support for database connection string and server port.
- Health-check endpoint `GET /api/health` returns `200 OK`.

**Tasks:**
- Scaffold project structure.
- Add environment variable handling.
- Configure linter/formatter.
- Implement health-check route.

---

### Story 1.2 — Database Schema & Migrations

**As a** developer,
**I want** the database schema created via migrations,
**So that** the schema is version-controlled and reproducible.

**Acceptance Criteria:**
- Tables created: `categories`, `recipes`, `ingredients`, `steps`.
- All PKs, FKs, indexes, and constraints match the data model spec.
- `ON DELETE CASCADE` on `ingredients.recipe_id` and `steps.recipe_id`.
- `ON DELETE SET NULL` on `recipes.category_id`.
- Unique constraint on `(recipe_id, position)` in `steps`.
- Unique index on `categories.name`.
- Migrations can be run and rolled back cleanly.

**Tasks:**
- Write migration for `categories` table.
- Write migration for `recipes` table.
- Write migration for `ingredients` table.
- Write migration for `steps` table.
- Add indexes: `idx_recipe_title`, `idx_recipe_category_id`, `idx_ingredient_name`.
- Verify rollback works.

---

### Story 1.3 — Seed Data (Optional)

**As a** developer,
**I want** a seed script that populates the database with sample recipes,
**So that** I can test endpoints without manual data entry.

**Acceptance Criteria:**
- At least 5 categories and 20 recipes with ingredients and steps are seeded.
- Seed script is idempotent (safe to re-run).

---

## Epic 2: Category Management

### Story 2.1 — List Categories

**As a** consumer of the API,
**I want** to retrieve all categories,
**So that** I can populate a filter/dropdown.

**Endpoint:** `GET /api/categories`
**Response:** `200` — array of `{ category_id, name }`, ordered alphabetically.

---

### Story 2.2 — Create Category

**As a** consumer of the API,
**I want** to create a new category,
**So that** recipes can be organized.

**Endpoint:** `POST /api/categories`
**Request body:** `{ "name": "Desserts" }`
**Response:** `201` — created category object.

**Validation:**
- `name` is required, max 100 chars.
- `name` must be unique (return `409 Conflict` if duplicate).

---

### Story 2.3 — Update Category

**As a** consumer of the API,
**I want** to rename a category,
**So that** category names stay accurate.

**Endpoint:** `PUT /api/categories/:id`
**Request body:** `{ "name": "New Name" }`
**Response:** `200` — updated category object.
**Errors:** `404` if not found, `409` if name conflicts.

---

### Story 2.4 — Delete Category

**As a** consumer of the API,
**I want** to delete a category,
**So that** unused categories can be cleaned up.

**Endpoint:** `DELETE /api/categories/:id`
**Response:** `204 No Content`.
**Behavior:** Recipes linked to this category get `category_id = NULL`.
**Errors:** `404` if not found.

---

## Epic 3: Recipe CRUD

### Story 3.1 — Create Recipe

**As a** visitor,
**I want** to create a recipe with ingredients and steps in a single request,
**So that** the recipe is saved atomically.

**Endpoint:** `POST /api/recipes`

**Request body:**
```json
{
  "title": "Spaghetti Carbonara",
  "description": "Classic Roman pasta dish.",
  "preparation_time_min": 30,
  "category_id": "uuid-or-int",
  "image_url": "https://example.com/img.jpg",
  "ingredients": [
    { "name": "Spaghetti", "quantity": "400", "unit": "g" },
    { "name": "Eggs", "quantity": "4", "unit": null }
  ],
  "steps": [
    { "position": 1, "description": "Boil water and cook pasta." },
    { "position": 2, "description": "Mix eggs and cheese." }
  ]
}
```

**Response:** `201` — full recipe object with nested ingredients and steps.

**Validation:**
- `title` required.
- At least one step required.
- `step.position` values must be unique.
- If `category_id` is provided, it must reference an existing category (or return `400`).

**Transaction:** Entire operation wrapped in a DB transaction — if any part fails, nothing is committed.

---

### Story 3.2 — Get Recipe Detail

**As a** visitor,
**I want** to view a single recipe with all its details,
**So that** I can read the full recipe.

**Endpoint:** `GET /api/recipes/:id`

**Response:** `200` — recipe object including:
- Recipe fields (title, description, preparation_time_min, image_url, created_at, updated_at).
- Category object `{ category_id, name }` or `null`.
- Ingredients array.
- Steps array ordered by `position`.

**Errors:** `404` if not found.

---

### Story 3.3 — Update Recipe

**As a** visitor,
**I want** to update any recipe,
**So that** I can fix mistakes or improve it.

**Endpoint:** `PUT /api/recipes/:id`

**Behavior:**
- Top-level fields are updated directly.
- Ingredients: existing rows are deleted, new ones inserted (replace strategy).
- Steps: existing rows are deleted, new ones inserted (replace strategy).
- `updated_at` is refreshed.
- Wrapped in a transaction.

**Validation:** Same as create.
**Response:** `200` — updated recipe object.
**Errors:** `404` if not found.

---

### Story 3.4 — Delete Recipe

**As a** visitor,
**I want** to permanently delete a recipe,
**So that** it no longer appears anywhere.

**Endpoint:** `DELETE /api/recipes/:id`
**Response:** `204 No Content`.
**Behavior:** Ingredients and steps are cascade-deleted by the database.
**Errors:** `404` if not found.

---

## Epic 4: Search, Filter & List

### Story 4.1 — List Recipes (Paginated)

**As a** visitor,
**I want** to see a paginated list of recipes,
**So that** I can browse what's available.

**Endpoint:** `GET /api/recipes`

**Query params:**

| Param | Type | Default | Description |
|-------|------|---------|-------------|
| `page` | int | 1 | Page number |
| `limit` | int | 20 | Items per page (max 100) |
| `sort` | string | `updated` | `updated` (desc) or `alpha` (asc) |

**Response:** `200`
```json
{
  "data": [ { "recipe_id", "title", "description", "image_url", "category", "updated_at" } ],
  "pagination": { "page": 1, "limit": 20, "total": 143 }
}
```

---

### Story 4.2 — Search Recipes

**As a** visitor,
**I want** to search recipes by keyword,
**So that** I can find what I'm looking for.

**Query param:** `q=pasta`

**Behavior:**
- Search across `Recipe.title`, `Category.name`, `Ingredient.name`.
- Return distinct recipes matching any of the three.
- Case-insensitive, partial match (`ILIKE '%term%'` or equivalent).

**Performance target:** < 2 s for 50k recipes with proper indexes.

---

### Story 4.3 — Filter by Category

**As a** visitor,
**I want** to filter recipes by category,
**So that** I only see recipes of a specific type.

**Query param:** `category_id=uuid-or-int`

**Behavior:**
- Can be combined with `q` (search + filter).
- Returns only recipes where `category_id` matches.

---

## Epic 5: Error Handling & Validation

### Story 5.1 — Global Error Handling

**As a** consumer of the API,
**I want** consistent error responses,
**So that** I can handle errors predictably.

**Acceptance Criteria:**
- All errors follow the format: `{ "error": { "code": "VALIDATION_ERROR", "message": "..." } }`.
- `400` for validation errors (with field-level details if possible).
- `404` for missing resources.
- `409` for unique constraint violations.
- `500` for unexpected server errors (no stack traces in production).

---

### Story 5.2 — Input Validation

**As a** consumer of the API,
**I want** clear validation errors when I send bad data,
**So that** I know what to fix.

**Acceptance Criteria:**
- Request bodies are validated before any DB operation.
- Missing required fields, wrong types, out-of-range values all return `400` with descriptive messages.
- `category_id` foreign key existence is checked before insert/update.

---

## Epic 6: Deployment & DevOps

### Story 6.1 — Dockerize the Application

**As a** developer,
**I want** a Dockerfile and docker-compose setup,
**So that** the app and database can be spun up in one command.

**Acceptance Criteria:**
- `docker-compose up` starts both the API server and the database.
- Migrations run automatically on startup (or via a separate command).
- Environment variables are configurable via `.env`.

---

## Story Priority & Suggested Sprint Plan

| Priority | Stories | Sprint |
|----------|---------|--------|
| **P0 — Must Have** | 1.1, 1.2, 3.1, 3.2, 3.3, 3.4, 4.1 | Sprint 1 |
| **P0 — Must Have** | 2.1, 2.2, 2.3, 2.4, 4.2, 4.3, 5.1, 5.2 | Sprint 2 |
| **P1 — Should Have** | 1.3, 6.1 | Sprint 3 |
