# NestJS Modular Monolith — Auth + User CRUD

## Overview

Build a production-grade NestJS modular monolith API with Clean Architecture, DDD patterns, and strict module isolation. Single bounded context (`identity`) handles both authentication and user management.

## Confirmed Stack

| Layer         | Choice                   |
|---------------|--------------------------|
| HTTP Adapter  | Fastify                  |
| ORM           | Prisma                   |
| Database      | PostgreSQL                |
| Auth          | Passport + JWT           |
| Validation    | class-validator          |
| Docs          | Swagger / OpenAPI        |

## Bounded Contexts

**identity** — owns all user-related state: registration, login, profile, password hashing.
**shared** — infrastructure (Prisma, filters, guards, decorators, event publisher). Not a domain module.

## Folder Structure

```
src/
  shared/
    infrastructure/
      database/         # PrismaService, PrismaModule
      filters/          # HttpExceptionFilter
      guards/           # JwtAuthGuard, RolesGuard
      decorators/       # @Public(), @CurrentUser()
      events/           # InMemoryEventPublisher, EventPublisherModule
    contracts/
      events/           # DomainEvent interface, IdentityUserCreatedEvent
  modules/
    identity/
      domain/
        entities/       # IdentityUser entity
        exceptions/     # UserNotFoundError, InvalidCredentialsError, etc.
        repositories/   # IUserRepository interface + token
      application/
        services/       # UserService, AuthService
        dtos/           # CreateUserDto, LoginDto, UpdateUserDto, UserResponseDto
      infrastructure/
        repositories/   # PrismaUserRepository
        strategies/     # JwtStrategy
        hasher/         # BcryptPasswordHasher
      presentation/
        controllers/    # AuthController, UserController
      identity.module.ts
  app.module.ts
  main.ts
prisma/
  schema.prisma
.env
```

## API Endpoints

| Method | Route              | Auth   | Description          |
|--------|--------------------|--------|----------------------|
| POST   | /api/auth/register | Public | Create account + JWT |
| POST   | /api/auth/login    | Public | Authenticate + JWT   |
| GET    | /api/users         | JWT    | List all users       |
| GET    | /api/users/me      | JWT    | Get current user     |
| GET    | /api/users/:id     | JWT    | Get user by ID       |
| PATCH  | /api/users/:id     | JWT    | Update user          |
| DELETE | /api/users/:id     | JWT    | Delete user          |

## Implementation Checklist

- [ ] **setup-deps** — Install Fastify, Prisma, Passport/JWT, bcrypt, Swagger, class-validator, event-emitter, config
- [ ] **setup-env** — Create `.env` with `DATABASE_URL` and `JWT_SECRET`
- [ ] **setup-prisma** — Create `prisma/schema.prisma` with `IdentityUser` model (module-prefixed), run `prisma generate` + `prisma migrate dev`
- [ ] **shared-prisma** — Create `PrismaService` + `PrismaModule` (global)
- [ ] **shared-filters** — Create `HttpExceptionFilter` with domain error registry
- [ ] **shared-contracts** — Create `DomainEvent` interface + `IdentityUserCreatedEvent` contract
- [ ] **shared-events** — Create `InMemoryEventPublisher` + `EventPublisherModule`
- [ ] **shared-guards** — Create `JwtAuthGuard` (with `@Public()` bypass) + `RolesGuard`
- [ ] **shared-decorators** — Create `@Public()`, `@CurrentUser()` decorators
- [ ] **identity-domain** — `IdentityUser` entity, domain exceptions, `IUserRepository` interface
- [ ] **identity-services** — `UserService` (CRUD) + `AuthService` (register/login/JWT sign)
- [ ] **identity-dtos** — `CreateUserDto`, `LoginDto`, `UpdateUserDto`, `UserResponseDto` (Swagger annotated)
- [ ] **identity-hasher** — `BcryptPasswordHasher` service
- [ ] **identity-strategy** — `JwtStrategy` (passport-jwt)
- [ ] **identity-repo** — `PrismaUserRepository` (implements `IUserRepository`)
- [ ] **identity-controllers** — `AuthController` + `UserController`
- [ ] **identity-module** — `identity.module.ts` wiring all providers
- [ ] **app-module** — `AppModule` importing `IdentityModule` + global guards + `ConfigModule`
- [ ] **main-bootstrap** — Fastify bootstrap with `ValidationPipe`, Swagger, global prefix `/api`
- [ ] **unit-tests** — Unit tests for `AuthService` and `UserService`
- [ ] **validate-isolation** — Run state isolation checks (no duplicate models, no cross-module imports)

## Key Architecture Rules

### Module Isolation
- Entities **must** be prefixed with their module name: `IdentityUser`, not `User`
- Database tables use `@@map("identity_users")` naming convention
- Cross-module references use **IDs only** — never foreign key relations across modules
- Cross-module communication goes through **events**, not direct service injection

### Clean Architecture Dependency Flow
```
Presentation → Application → Domain ← Infrastructure
```
- Domain has **zero** external dependencies
- Infrastructure implements domain interfaces (Repository pattern)
- Application orchestrates domain logic via injected interfaces

### DI Token Pattern
```typescript
// Domain defines the interface and token
export const USER_REPOSITORY = Symbol('IUserRepository')
export interface IUserRepository { ... }

// Infrastructure implements
export class PrismaUserRepository implements IUserRepository { ... }

// Module binds them
{ provide: USER_REPOSITORY, useClass: PrismaUserRepository }

// Service consumes via token
constructor(@Inject(USER_REPOSITORY) private repo: IUserRepository) {}
```

### JWT Auth Flow
1. `POST /auth/register` — hash password → save user → sign JWT → return token
2. `POST /auth/login` — find user → verify password → sign JWT → return token
3. Protected routes — `JwtAuthGuard` extracts Bearer token → `JwtStrategy.validate()` → attaches user to request
4. `@Public()` decorator bypasses the global guard for open endpoints

## Learning Opportunities

After completing each phase, use the `learning-opportunities` skill to get interactive exercises on:
- Clean Architecture layers and dependency flow
- DDD entities vs value objects
- Repository pattern and DI token binding
- JWT auth flow with Passport strategies
- Module boundaries and event-driven communication
