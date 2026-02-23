# PRD — Recipe Manager Backend

## 1. Overview

A public REST API backend for a recipe management application. No authentication is required — all endpoints are publicly accessible. The backend exposes CRUD operations for recipes, ingredients, steps, and categories, along with search and filtering capabilities.

## 2. Goals

- Provide a clean, well-structured RESTful API for recipe management.
- Support full CRUD on recipes (with nested ingredients and steps), and categories.
- Enable search by title, category name, and ingredient name.
- Enable filtering by category and sorting by recency or alphabetical order.
- Maintain referential integrity via foreign keys and cascade rules.
- Keep the system simple: no auth, no audit trail, no soft deletes.

## 3. Scope (Backend Only)

### In Scope

- REST API endpoints for recipes, categories, ingredients, and steps.
- Database schema with proper indexing and constraints.
- Search and filter logic (title, category, ingredient).
- Sorting (most recently updated, alphabetical).
- Pagination on list endpoints.
- Input validation and error handling.
- Cascade delete for ingredients and steps when a recipe is removed.
- `ON DELETE SET NULL` on `Recipe.category_id` when a category is deleted.

### Out of Scope

- Frontend / UI.
- Authentication and authorization.
- Image upload and storage (only `image_url` is stored).
- Audit trail, versioning, or soft deletes.
- Rate limiting and abuse protection (acceptable for PoC).

## 4. Functional Requirements

### FR-1: Recipe CRUD

| Operation | Description |
|-----------|-------------|
| **Create** | Accept title, description, prep time, category_id, image_url, a list of ingredients, and an ordered list of steps. At least one step is required. |
| **Read (single)** | Return the full recipe with its category, ingredients (unordered), and steps (ordered by position). |
| **Read (list)** | Return a paginated list of recipes with title, image_url, short description, and category name. Support query params for search, filter, and sort. |
| **Update** | Accept a full or partial update of recipe fields, ingredients, and steps. Refresh `updated_at`. Ingredients and steps are replaced wholesale on update (delete-and-reinsert strategy). |
| **Delete** | Permanently delete the recipe. Ingredients and steps are cascade-deleted. |

### FR-2: Category CRUD

| Operation | Description |
|-----------|-------------|
| **Create** | Accept a unique category name. |
| **Read (list)** | Return all categories (for dropdown population). |
| **Update** | Rename a category. |
| **Delete** | Delete category; linked recipes get `category_id = NULL`. |

### FR-3: Search & Filter

| Feature | Details |
|---------|---------|
| **Search** | Single query parameter `q` searches across `Recipe.title`, `Category.name`, and `Ingredient.name`. Results are distinct recipes. |
| **Filter** | Optional `category_id` query parameter restricts results to a single category. |
| **Sort** | `sort` param: `updated` (default, descending) or `alpha` (ascending by title). |
| **Pagination** | `page` and `limit` (default 20, max 100). Response includes total count. |

### FR-4: Validation Rules

- `Recipe.title` is required, max 255 characters.
- `Recipe.preparation_time_min` must be a positive integer if provided.
- Each recipe must have at least one step.
- `Step.position` values must be unique within a recipe and start at 1.
- `Ingredient.name` is required.
- `Ingredient.quantity` is required.
- `Category.name` is required, unique, max 100 characters.

## 5. Non-Functional Requirements

| Requirement | Target |
|-------------|--------|
| **Response time** | Search/filter < 2 s for up to 50k recipes. |
| **Payload format** | JSON (request and response). |
| **Error format** | Consistent JSON error envelope: `{ "error": { "code": "...", "message": "..." } }`. |
| **HTTP status codes** | Standard usage: 200, 201, 204, 400, 404, 409, 500. |
| **Database** | Relational (PostgreSQL recommended; MySQL acceptable). |
| **Deployment** | Containerizable (Docker). |

## 6. API Endpoints Summary

### Recipes

| Method | Path | Description |
|--------|------|-------------|
| GET | `/api/recipes` | List/search/filter recipes (paginated) |
| GET | `/api/recipes/:id` | Get recipe detail with ingredients & steps |
| POST | `/api/recipes` | Create a new recipe |
| PUT | `/api/recipes/:id` | Update an existing recipe |
| DELETE | `/api/recipes/:id` | Delete a recipe |

### Categories

| Method | Path | Description |
|--------|------|-------------|
| GET | `/api/categories` | List all categories |
| POST | `/api/categories` | Create a category |
| PUT | `/api/categories/:id` | Rename a category |
| DELETE | `/api/categories/:id` | Delete a category (SET NULL on recipes) |

## 7. Success Criteria

- All CRUD operations work correctly with proper status codes and validation.
- Search across title, category, and ingredient returns accurate results under 2 s.
- Cascade and SET NULL behaviors are enforced at the database level.
- The API is fully usable via tools like curl or Postman without any auth setup.
