# Changelog

All notable changes to the ClimateGuard API are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.0.0] - 2026-12-08

### Added
- Initial release of the ClimateGuard REST API under `/api/v1`.
- Authentication endpoints (`POST /api/v1/auth/login`, `POST /api/v1/auth/register`).
- Region CRUD endpoints (`GET/POST /api/v1/regions`, `GET /api/v1/regions/{id}`).
- Climate observation endpoints (`POST /api/v1/observations`, `GET /api/v1/observations/region/{id}/stats`).
- Flood event endpoints (`POST /api/v1/flood-events`, `GET /api/v1/flood-events/high-risk`).
- JWT-based security with USER and ADMIN roles.
- Flyway database migrations (V1–V5).
- OpenAPI / Swagger UI documentation at `/swagger-ui.html`.
- Docker Compose setup for local development.
- API versioning convention documented in `README.md`.
