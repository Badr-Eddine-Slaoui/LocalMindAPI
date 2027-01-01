# LocalMindAPI

**Community question-and-answer platform · Full-stack web application**

LocalMindAPI is a forum-style web application where users can publish questions, reply to discussions and bookmark questions. It combines a Laravel REST API with a Nuxt frontend, a legacy Blade web interface, relational data modeling and role-based administration. This repository represents the original PHP-FPM/Nginx implementation.

## Features

- Public question browsing and detail views; authenticated question and answer management.
- JWT registration, login, user profile and logout endpoints.
- Saved questions and a role-gated administration dashboard.
- Nuxt 4 interface, Pinia stores, Tailwind CSS and Vue Quill editor integration.
- Laravel Blade web routes alongside the JSON API.
- PostgreSQL persistence, Eloquent models and migrations; Swagger/OpenAPI annotations.
- Docker Compose development and production configurations, Docker Hub image publishing and an SSH deployment workflow.

## Technology stack

| Layer | Technologies |
|---|---|
| Backend | PHP 8.2+ (PHP 8.3 container), Laravel 12, Eloquent, Tymon JWT Auth, L5 Swagger |
| Frontend | Nuxt 4, Vue 3, TypeScript, Pinia 3, persisted-state plugin, Tailwind CSS, Vue Quill, Tom Select |
| Database | PostgreSQL 17 |
| Development | Docker Compose, Nginx, pgAdmin, PlantUML, PHPUnit |
| Deployment | GitHub Actions, Docker Hub, SSH/EC2, PHP-FPM/Nginx |

## Architecture

```text
Browser
  ├── Nuxt / Vue / Pinia ── HTTP JSON / JWT ── Laravel API
  └── Laravel Blade pages ── session-based web routes
                                      │
                                  Eloquent
                                      │
                                  PostgreSQL
```

The primary entities are User, Question, Answer and Favorite. See the [ER diagram](uml/ERD.md), [class diagram](uml/ClassDiagram.puml) and [use-case diagram](uml/UseCaseDiagram.puml).

```text
LocalMindAPI/
├── backend/
│   ├── app/Http/Controllers/Api/  # API controllers
│   ├── app/Http/Middleware/       # Authentication and roles
│   ├── app/Models/                # Eloquent entities
│   ├── database/migrations/       # Relational schema
│   ├── routes/                   # API and web routes
│   ├── resources/views/          # Blade UI
│   ├── storage/api-docs/          # Generated OpenAPI JSON
│   └── tests/                    # Laravel starter tests
├── frontend/
│   ├── app/pages/                 # Nuxt pages
│   ├── app/middleware/            # Navigation guards
│   ├── app/utils/api.ts           # API client
│   ├── stores/                   # Pinia state
│   └── types/                    # TypeScript types
├── nginx/                        # PHP-FPM/reverse proxy configs
├── uml/                          # Architecture diagrams
├── docker-compose.yml            # Local development
└── .github/workflows/deploy.yml   # Image build and deployment
```

## Local development

Prerequisites: Git, Docker Engine and Compose v2. The local development Compose configuration uses PHP-FPM/Nginx. Use an isolated development database and local-only credentials.

```bash
git clone https://github.com/Badr-Eddine-Slaoui/LocalMindAPI.git
cd LocalMindAPI
cp .env.example .env
cp .env.laravel.example backend/.env
cp .env.nuxt.example frontend/.env
```

Set the root mount paths (`LOCAL_PATH`, `FRONTEND_PATH`, `PUML_PATH`) to the appropriate repository directories and configure local ports. In the backend environment, set PostgreSQL connection details to the Compose database service and match them to the root configuration. In the frontend environment, set `NUXT_PUBLIC_API_BASE` to a browser-reachable HTTP API URL ending in `/api` (for example, `http://localhost:8080/api` if that is your configured Nginx port). The default internal FastCGI address is not a browser HTTP endpoint.

```bash
docker compose up -d postgres
docker compose build app nuxt
docker compose run --rm app composer install
docker compose run --rm app php artisan key:generate
docker compose run --rm app php artisan jwt:secret
docker compose run --rm app php artisan migrate
docker compose run --rm nuxt npm ci
docker compose up -d
docker compose ps
```

Use the frontend host port configured by `NUXT_PORT`. The Laravel web/API service is accessible through `PHP_PORT`. For API discovery, use the tracked [OpenAPI JSON](backend/storage/api-docs/api-docs.json) and `php artisan route:list` in the app container. If using different origins, verify the API's CORS configuration and test authentication and write requests.

**Configuration safety:** Keep real environment files and JWT secrets outside version control; verify ignore rules for both application directories and the deployment-specific environment files. Use a local development environment rather than sending credentials to a deployed service. Do not use production credentials in these commands.

## API overview

Paths below are relative to `/api`.

| Area | Routes | Access |
|---|---|---|
| Authentication | POST /register, POST /login | Guest |
| Session | GET /me, POST /logout | Authenticated |
| Questions | GET /questions, GET /questions/{question} | Public |
| Question changes | POST /questions, PUT/PATCH /questions/{question}, DELETE /questions/{question} | Authenticated; record ownership must be enforced |
| Favorites | GET /favorites, POST/DELETE /favorites/{question} | Authenticated |
| Answers | POST /answers/{question}, PUT/DELETE /answers/{answer} | Authenticated; record ownership must be enforced |
| Admin | GET /admin | Admin |

## Verification and maintenance

Suggested non-production checks:

```bash
docker compose exec app php artisan route:list
docker compose exec app php artisan test
docker compose exec nuxt npm run build
```

The repository contains Laravel starter tests; targeted authorization, API-contract, frontend and integration checks are recommended. The documentation update is based on static review of routes, selected controllers, migrations, dependency manifests, frontend auth/API integration, and deployment files; it does not certify runtime behavior or security.

## Audit priorities

| Priority | Area | Recommended follow-up |
|---|---|---|
| High | Access control | Add record-level authorization policies and negative tests for cross-user operations. Check that public response fields expose only intended profile attributes. |
| Medium | Question detail retrieval | Test that each requested question ID returns the correct bound resource. |
| Medium | Favorites | Enforce a unique user/question pair and make add/remove behavior idempotent. |
| Medium | API pagination | Paginate question lists and avoid loading unnecessary nested data. |
| Medium | Browser routing/auth | Test middleware on client navigation, token expiry, and 401/403 handling; maintain server-side enforcement. |
| Medium | Development configuration | Validate browser-accessible API configuration, environment exclusions and reproducible setup in a clean checkout. |
| Medium | Deployment | Add pre-deploy checks, bounded migration retries and a rollback plan; avoid indiscriminate cleanup of shared Docker resources. |

## Production and version history

The main-branch GitHub Actions workflow builds backend/frontend production images tagged with the commit SHA, pushes them to Docker Hub, then deploys via SSH using `docker-compose.prod.yml`. The workflow stops the old release before starting the new one, so uninterrupted availability is not guaranteed. Review the environment files and proxy configuration before any release.

[LocalMindAPI V2](https://github.com/Badr-Eddine-Slaoui/LocalMindAPI-V2) explores a different deployment architecture using Octane/FrankenPHP and blue-green releases.

## License

The backend Composer manifest retains the Laravel skeleton's MIT declaration. No standalone repository-level license file was found. This README does not assign or change the project's license; confirm licensing and third-party terms with the owner before redistributing any code or assets.

## Author

Badr Eddine Slaoui — full-stack development and software engineering portfolio.
