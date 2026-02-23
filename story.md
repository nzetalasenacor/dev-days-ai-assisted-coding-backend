# Concrete User Story — Create Recipe API

## User Story

As a **visitor**, I want to **create a recipe (including optional ingredients and required steps) via a REST API in a single request**, so that **the recipe is saved atomically and can be used consistently by clients**.

## Acceptance Criteria

### API Contract

- Endpoint: `POST /api/recipes` (JSON request body).
- No authentication required; anonymous clients may call this endpoint.
- Request body supports these top-level fields:
  - `title` (string, required)
  - `description` (string, optional)
  - `preparation_time_min` (integer, optional)
  - `category_id` (string or integer, optional)
  - `image_url` (string, optional)
  - `ingredients` (array of objects, optional)
  - `steps` (array of objects, required, non-empty)
- `ingredients` entries:
  - `name` (string)
  - `quantity` (string)
  - `unit` (string or `null`)
- `steps` entries:
  - `position` (integer)
  - `description` (string)

### Validation Rules

- `title`
  - Required.
  - Length: 1–200 characters.
- `description`
  - Optional.
  - If provided, max 1000 characters.
- `preparation_time_min`
  - Optional.
  - If provided, must be a positive integer (no upper bound in this story).
- `image_url`
  - Optional.
  - If provided, must be a valid `http` or `https` URL.
- `category_id`
  - Optional.
  - If provided and exists, recipe is linked to that category.
  - If provided but does **not** exist, it is treated as `null` (no validation error).
- `steps`
  - Required and must contain at least one element.
  - All `position` values within the recipe are unique.
- `ingredients`
  - Optional (may be omitted or empty).
- Requests violating any of the above rules (except the relaxed `category_id` behavior) result in `400 Bad Request`.

### Behavior & Transactionality

- On a valid request:
  - The recipe, ingredients, and steps are created in a single database transaction.
  - If any part of the operation fails, the whole transaction is rolled back; no partial data is stored.
- On success:
  - Response status: `201 Created`.
  - Response body contains the full recipe object, including:
    - Recipe fields (e.g., `recipe_id`, `title`, `description`, `preparation_time_min`, `image_url`, timestamps as defined in the backend).
    - Category object (if the final `category_id` is non-null) or `null`.
    - Full list of ingredients as stored.
    - Full list of steps ordered by `position`.

### Error Handling Format

- All errors use the global envelope:
  - `{ "error": { "code": "<ERROR_CODE>", "message": "<human-readable message>" } }`
- Validation failures (e.g., missing `title`, invalid `image_url`, empty `steps`):
  - Status: `400 Bad Request`.
  - `error.code = "VALIDATION_ERROR"`.
  - `error.message` clearly indicates which field(s) are invalid; field-level details may be included as per global conventions.
- Unexpected server errors:
  - Status: `500 Internal Server Error`.
  - `error.code` indicates a server error (e.g., `INTERNAL_SERVER_ERROR`).
  - No stack traces or sensitive internal details are exposed in production.

## Domain / Business Notes

- **Anonymous creation**: Recipes can be created without authentication, which lowers friction but increases spam/abuse risk. Future stories may add rate limiting, moderation, or optional auth.
- **Category behavior**: Treating unknown `category_id` values as `null` (instead of failing with `400`) favors robustness over strictness and should be clearly communicated to API consumers.
- **Ingredients optionality**: Allowing recipes with steps but no ingredients supports very simple recipes or notes, but may affect ingredient-based search or UI expectations; this can be tightened in later stories.
- **Future scalability**: No explicit max counts for ingredients/steps are defined here. If performance or UX issues arise, future stories can introduce explicit limits without changing the fundamental contract.
