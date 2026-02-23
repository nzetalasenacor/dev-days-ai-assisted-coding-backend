# Technical Solution — Recipe Manager Backend

This document describes a simple Spring Boot–based backend for the Recipe Manager, aligned with the PRD and user stories.

## 1. Technology Stack

| Layer | Choice | Rationale |
|-------|--------|-----------|
| **Runtime** | Java 17+ (JVM) | Long-term support, mature ecosystem, good performance. |
| **Framework** | Spring Boot 3 (Spring Web) | Convention-over-configuration, embedded server, rapid development. |
| **Language** | Java | Widely adopted, strong tooling, fits Spring ecosystem. |
| **Database** | PostgreSQL 16 | Robust relational DB, `ILIKE` for search, excellent indexing. |
| **ORM** | Spring Data JPA (Hibernate) | Simplified CRUD, pagination, and query support. |
| **Migrations** | Flyway | Versioned, repeatable SQL migrations. |
| **Validation** | Jakarta Bean Validation (JSR 380) | Declarative validation on DTOs and entities. |
| **Containerization** | Docker + Docker Compose | Reproducible dev/prod environments. |
| **Testing** | JUnit 5 + Spring Boot Test + MockMvc | Unit and integration testing of controllers and services. |

## 2. Project Structure

The backend is a standard Maven-based Spring Boot application.

```text
.
├── pom.xml
├── src/
│   ├── main/
│   │   ├── java/
│   │   │   └── com/senacor/dev/days/ai_assisted_coding_service/
│   │   │       ├── AiAssistedCodingServiceApplication.java   # Spring Boot entry point
│   │   │       ├── recipe/
│   │   │       │   ├── controller/
│   │   │       │   │   ├── RecipeController.java
│   │   │       │   │   └── CategoryController.java
│   │   │       │   ├── service/
│   │   │       │   │   ├── RecipeService.java
│   │   │       │   │   └── CategoryService.java
│   │   │       │   ├── repository/
│   │   │       │   │   ├── RecipeRepository.java
│   │   │       │   │   ├── CategoryRepository.java
│   │   │       │   │   ├── IngredientRepository.java
│   │   │       │   │   └── StepRepository.java
│   │   │       │   ├── domain/
│   │   │       │   │   ├── Recipe.java
│   │   │       │   │   ├── Category.java
│   │   │       │   │   ├── Ingredient.java
│   │   │       │   │   └── Step.java
│   │   │       │   └── dto/
│   │   │       │       ├── RecipeRequest.java
│   │   │       │       └── RecipeResponse.java
│   │   └── resources/
│   │       ├── application.properties
│   │       └── db/migration/           # Flyway SQL migrations (V001__create_tables.sql, ...)
│   └── test/
│       └── java/
│           └── com/senacor/dev/days/ai_assisted_coding_service/
│               ├── RecipeControllerIT.java
│               └── CategoryControllerIT.java
└── Dockerfile
```

The exact package names and classes may vary, but the structure separates concerns into controller, service, repository, domain, and DTO layers.

## 3. Database Schema (DDL)

Relational model as defined in the PRD.

```sql
-- Categories
CREATE TABLE categories (
    category_id   SERIAL PRIMARY KEY,
    name          VARCHAR(100) NOT NULL,
    created_at    TIMESTAMP NOT NULL DEFAULT NOW(),
    updated_at    TIMESTAMP NOT NULL DEFAULT NOW()
);
CREATE UNIQUE INDEX idx_category_name_unique ON categories(name);

-- Recipes
CREATE TABLE recipes (
    recipe_id           SERIAL PRIMARY KEY,
    category_id         INT REFERENCES categories(category_id) ON DELETE SET NULL,
    title               VARCHAR(255) NOT NULL,
    description         TEXT,
    preparation_time_min INT CHECK (preparation_time_min > 0),
    image_url           TEXT,
    created_at          TIMESTAMP NOT NULL DEFAULT NOW(),
    updated_at          TIMESTAMP NOT NULL DEFAULT NOW()
);
CREATE INDEX idx_recipe_title ON recipes(title);
CREATE INDEX idx_recipe_category_id ON recipes(category_id);

-- Ingredients
CREATE TABLE ingredients (
    ingredient_id  SERIAL PRIMARY KEY,
    recipe_id      INT NOT NULL REFERENCES recipes(recipe_id) ON DELETE CASCADE,
    name           VARCHAR(255) NOT NULL,
    quantity       DECIMAL(10,2) NOT NULL,
    unit           VARCHAR(50)
);
CREATE INDEX idx_ingredient_name ON ingredients(name);

-- Steps
CREATE TABLE steps (
    step_id     SERIAL PRIMARY KEY,
    recipe_id   INT NOT NULL REFERENCES recipes(recipe_id) ON DELETE CASCADE,
    position    INT NOT NULL,
    description TEXT NOT NULL,
    UNIQUE (recipe_id, position)
);
```

Migrations are implemented as Flyway SQL files under `src/main/resources/db/migration`.

## 4. API Design

### 4.1 Base URL

```text
/api
```

### 4.2 Recipes

#### `GET /api/recipes`

List recipes with search, filter, sort, and pagination.

**Query Parameters:**

| Param | Type | Default | Description |
|-------|------|---------|-------------|
| `q` | string | — | Search term (title, category name, ingredient name) |
| `category_id` | int | — | Filter by category |
| `sort` | string | `updated` | `updated` or `alpha` |
| `page` | int | 1 | Page number |
| `limit` | int | 20 | Results per page (max 100) |

**Response `200`:**

```json
{
  "data": [
    {
      "recipe_id": 1,
      "title": "Spaghetti Carbonara",
      "description": "Classic Roman pasta dish.",
      "image_url": "https://...",
      "preparation_time_min": 30,
      "category": { "category_id": 2, "name": "Pasta" },
      "updated_at": "2025-06-01T12:00:00Z"
    }
  ],
  "pagination": {
    "page": 1,
    "limit": 20,
    "total": 143
  }
}
```

**Search Implementation (SQL sketch):**

```sql
SELECT DISTINCT r.*
FROM recipes r
LEFT JOIN categories c ON r.category_id = c.category_id
LEFT JOIN ingredients i ON i.recipe_id = r.recipe_id
WHERE (
    r.title ILIKE '%term%'
    OR c.name ILIKE '%term%'
    OR i.name ILIKE '%term%'
)
AND ($category_id IS NULL OR r.category_id = $category_id)
ORDER BY r.updated_at DESC
LIMIT $limit OFFSET $offset;
```

In Spring Data JPA, this is implemented via a custom repository method using JPQL or the Criteria API.

#### `GET /api/recipes/:id`

**Response `200`:**

```json
{
  "recipe_id": 1,
  "title": "Spaghetti Carbonara",
  "description": "Classic Roman pasta dish.",
  "preparation_time_min": 30,
  "image_url": "https://...",
  "category": { "category_id": 2, "name": "Pasta" },
  "ingredients": [
    { "ingredient_id": 1, "name": "Spaghetti", "quantity": "400.00", "unit": "g" },
    { "ingredient_id": 2, "name": "Eggs", "quantity": "4.00", "unit": null }
  ],
  "steps": [
    { "step_id": 1, "position": 1, "description": "Boil water and cook pasta." },
    { "step_id": 2, "position": 2, "description": "Mix eggs and cheese." }
  ],
  "created_at": "2025-06-01T10:00:00Z",
  "updated_at": "2025-06-01T12:00:00Z"
}
```

#### `POST /api/recipes`

**Request body:** Full recipe with `ingredients[]` and `steps[]`.

**Response:** `201` — created recipe object (same shape as GET detail).

**Transaction:** Insert into `recipes`, then batch-insert into `ingredients` and `steps` inside a single service-layer transaction.

#### `PUT /api/recipes/:id`

**Request body:** Same shape as POST.

**Transaction:**
1. Update `recipes` row.
2. Delete all existing `ingredients` where `recipe_id = :id`.
3. Delete all existing `steps` where `recipe_id = :id`.
4. Batch-insert new `ingredients` and `steps`.
5. Refresh `updated_at`.

**Response:** `200` — updated recipe object.

#### `DELETE /api/recipes/:id`

**Response:** `204 No Content`.

Cascade handles child rows via `ON DELETE CASCADE` on foreign keys.

### 4.3 Categories

| Method | Path | Request Body | Response |
|--------|------|-------------|----------|
| GET | `/api/categories` | — | `200` — `[{ category_id, name }]` |
| POST | `/api/categories` | `{ "name": "..." }` | `201` — created category |
| PUT | `/api/categories/:id` | `{ "name": "..." }` | `200` — updated category |
| DELETE | `/api/categories/:id` | — | `204` |

## 5. Key Implementation Details

### 5.1 Transaction Handling

Recipe create and update operations touch multiple tables and must be atomic.

- The service methods for `POST /api/recipes` and `PUT /api/recipes/:id` are annotated with `@Transactional`.
- Within the transaction:
  - The `Recipe` entity is persisted/updated.
  - Child `Ingredient` and `Step` entities are inserted or replaced.
- If any exception is thrown during the process, the entire transaction is rolled back automatically by Spring.

### 5.2 Validation

Validation is applied on request DTOs using Bean Validation annotations, e.g.:

```java
public class RecipeRequest {

    @NotBlank
    @Size(max = 255)
    private String title;

    @Size(max = 1000)
    private String description;

    @Positive
    private Integer preparationTimeMin;

    @Pattern(regexp = "https?://.+")
    private String imageUrl;

    // steps, ingredients, categoryId, etc.
}
```

`@Valid` is used on controller method parameters so invalid requests result in `400 Bad Request` with a standardized error body.

### 5.3 Error Handling

A global exception handler provides consistent error envelopes:

- Implemented via `@ControllerAdvice` and `@ExceptionHandler` methods.
- Maps:
  - `MethodArgumentNotValidException` → `400` with `VALIDATION_ERROR`.
  - `EntityNotFoundException` (or custom `NotFoundException`) → `404`.
  - Data integrity violations (e.g., unique constraint) → `409`.
  - All other unexpected exceptions → `500` with `INTERNAL_ERROR`.

The JSON format follows:

```json
{ "error": { "code": "...", "message": "..." } }
```

### 5.4 Search & Pagination

- Search and filter are implemented in the repository layer using Spring Data JPA with custom queries.
- Pagination uses Spring Data's `Pageable` and `Page<T>` abstractions.
- Sorting is handled via the `sort` parameter mapped to `Sort.by("updatedAt").descending()` or `Sort.by("title").ascending()`.
- For up to ~50k recipes, indexed `ILIKE` queries on PostgreSQL are sufficient.
- If necessary, the application can later be extended with trigram indexes or full-text search without changing the external API.

### 5.5 Pagination SQL

Offset-based pagination is used for simplicity:

```sql
SELECT ... LIMIT $limit OFFSET ($page - 1) * $limit;
```

A separate `COUNT(*)` query (or `COUNT(*) OVER()` window function) provides the total for the response envelope.

## 6. Configuration & Environment Variables

Spring Boot uses `application.properties` / `application.yml` with environment overrides.

| Variable | Description | Example |
|----------|-------------|---------|
| `SERVER_PORT` | Server port | `8080` |
| `SPRING_DATASOURCE_URL` | JDBC connection string | `jdbc:postgresql://localhost:5432/recipes` |
| `SPRING_DATASOURCE_USERNAME` | DB user | `recipe_user` |
| `SPRING_DATASOURCE_PASSWORD` | DB password | `recipe_pass` |
| `SPRING_PROFILES_ACTIVE` | Active profile | `dev` / `prod` |

Example `application.properties` for local development:

```properties
server.port=8080
spring.datasource.url=jdbc:postgresql://localhost:5432/recipe_db
spring.datasource.username=recipe_user
spring.datasource.password=recipe_pass
spring.jpa.hibernate.ddl-auto=validate
spring.jpa.show-sql=false
spring.flyway.enabled=true
```

## 7. Docker Compose

```yaml
version: '3.8'
services:
  db:
    image: postgres:16-alpine
    environment:
      POSTGRES_USER: recipe_user
      POSTGRES_PASSWORD: recipe_pass
      POSTGRES_DB: recipe_db
    ports:
      - "5432:5432"
    volumes:
      - pgdata:/var/lib/postgresql/data

  api:
    build: .
    ports:
      - "8080:8080"
    environment:
      SPRING_DATASOURCE_URL: jdbc:postgresql://db:5432/recipe_db
      SPRING_DATASOURCE_USERNAME: recipe_user
      SPRING_DATASOURCE_PASSWORD: recipe_pass
      SPRING_PROFILES_ACTIVE: dev
    depends_on:
      - db

volumes:
  pgdata:
```

The Dockerfile builds a Spring Boot fat jar and runs it with `java -jar`.

## 8. Testing Strategy

| Level | Tool | What to test |
|-------|------|--------------|
| **Unit** | JUnit 5, Mockito | Service logic, validation rules, mappers. |
| **Integration** | Spring Boot Test + MockMvc | Full request/response cycle against an in-memory or test PostgreSQL DB. |
| **Manual / Smoke** | Postman / curl | End-to-end happy paths during development. |

Where reasonable, repository tests use transactional rollbacks to keep the database clean between test cases.

## 9. Future Considerations (Out of Scope for PoC)

- **Authentication:** Add Spring Security with JWT or session-based auth if the app moves beyond PoC.
- **Image Uploads:** Integrate with S3 or similar for actual file storage; currently only `image_url` is stored.
- **Full-Text Search:** Upgrade to PostgreSQL `tsvector` or an external search engine (e.g., Meilisearch, OpenSearch).
- **Rate Limiting:** Integrate rate limiting (e.g., via an API gateway or servlet filter) to prevent abuse.
- **Many-to-Many Categories:** Switch to a junction table `recipe_categories` if recipes can have multiple categories.
- **Soft Deletes:** Add `deleted_at` or `active` flags if logical deletes become necessary.
- **CI/CD:** GitHub Actions or similar pipeline for build, test, and deploy.
