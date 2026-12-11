# Member 1 — Backend & Deployment (~25%)

## Your Scope
- Full Spring Boot Backend (`smartcafe/`) + Database + REST APIs
- Remaining task: **Authentication & Authorization**
- Production & Deployment configs (`Dockerfile`, `.dockerignore`, `render.yaml`, `application-prod.properties`)
- Review & merge team Pull Requests into `main` on `https://github.com/mdiaad03-cloud/SmartCafe.git`

## Included Review Diff Files (27 files)
All new/updated backend files from `SmartCafe-review` that aren't yet on `origin/main`:
- Booking & Payment (`BookingController`, `BookingService`/`Impl`, `Order` updates)
- CORS, Exception Handling & Prod Seeder (`CorsConfig`, `GlobalExceptionHandler`, `ProdDataSeeder`)
- Docker, Render Blueprint & Production profile (`Dockerfile`, `render.yaml`, `application-prod.properties`, `pom.xml`)
- Integration & Unit Tests (`BookingAndPaymentIntegrationTest`, `BookingServiceImplTest`, `ProdDataSeederTest`, etc.)

## Push Steps
1. Copy the contents of this folder into the root of your local `SmartCafe` repo (overwriting updated files).
2. Add Authentication & Authorization.
3. Run `mvnw.cmd test` to verify all backend tests pass.
4. Commit & push to `main` (or via PR from `feature/backend-auth-deploy`).
