# ClimateGuard API

A production-ready REST API for climate observations and flood risk data,
seeded with real September 2024 Central European Flood data from Polish regions.

## Stack

Java 17 · Spring Boot 3.2 · PostgreSQL · Spring Security (JWT) · Flyway · MapStruct · Docker

## Quick Start

### With Docker (recommended)
```bash
cp .env.example .env
docker-compose up --build
```

### Local Development
```bash
# Start PostgreSQL
docker run --name pg-climateguard \
  -e POSTGRES_PASSWORD=password \
  -e POSTGRES_DB=climateguard \
  -p 5432:5432 -d postgres:15

# Run app
mvn spring-boot:run
```

## API Docs
Open http://localhost:8080/swagger-ui.html

## API Versioning

All endpoints are served under the `/api/v1` prefix. This is the current and only
major version of the API.

### Conventions

- **Major version in the URL path** (`/api/v1/...`). Breaking changes (removed
  fields, changed semantics, new required parameters) require a new major version.
- **Non-breaking additions** (new optional fields, new endpoints, new query
  parameters) are released within the same major version.
- Each version's changes are tracked in `CHANGELOG.md` at the repo root.

### Introducing a v2

1. **Create new controller classes** mapped to `/api/v2/...` (e.g. in a
   `com.climateguard.api.v2` package or alongside existing controllers).
2. **Reuse existing services and repositories** — the domain layer is
   version-agnostic; only the controller/DTO layer changes.
3. **Define new DTOs** if the request/response shape changes. Add MapStruct
   mappers per version as needed.
4. **Update `OpenApiConfig`** to tag or group v2 endpoints so they appear
   separately in Swagger UI.
5. **Document the migration path** in `CHANGELOG.md` and update this README.
6. **Keep v1 alive** for at least one deprecation cycle (announce via
   `Deprecation` and `Sunset` HTTP headers on v1 responses).
7. **Add integration tests** for the new version alongside existing v1 tests.

## Default Credentials
- **Admin**: `admin` / `admin123`

## Key Endpoints

| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| POST | /api/v1/auth/login | Public | Get JWT token |
| GET | /api/v1/regions | USER | List all regions |
| GET | /api/v1/observations/region/{id}/stats | USER | Climate stats |
| GET | /api/v1/flood-events/high-risk | USER | High risk events |
| POST | /api/v1/regions | ADMIN | Create region |

## Architecture

```
Controller → Service → Repository → PostgreSQL
```

Security: JWT Bearer token, role-based access (USER / ADMIN)

Database migrations managed by Flyway (V1–V5).
