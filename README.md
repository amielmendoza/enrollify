# Enrollify

A multi-tenant K-12 school enrollment system. One deployment serves many schools (tenants), and each school's data is kept separate automatically.

- **Backend:** .NET 8 API in [`backend/`](backend/) (Clean Architecture + CQRS with MediatR, EF Core on SQL Server)
- **Frontend:** Angular 18 app in [`enrollify.client/`](enrollify.client/) (standalone components, Tailwind CSS)

## Prerequisites

- [.NET 8 SDK](https://dotnet.microsoft.com/download) (a newer SDK also builds the `net8.0` projects)
- [Node.js 20+](https://nodejs.org/) and npm
- **SQL Server** you can connect to (Express, Developer, LocalDB or Docker all work). The account the API connects with must be allowed to **create databases**.

## Run it locally

### 1. Point the API at your SQL Server

The default connection string in [`appsettings.json`](backend/src/Enrollify.API/appsettings.json) is:

```
Server=localhost;Database=EnrollifyDb;Trusted_Connection=true;TrustServerCertificate=true;MultipleActiveResultSets=true
```

That works as-is on Windows with a default local SQL Server instance and Windows sign-in. **If your setup is different** (a named instance such as `.\SQLEXPRESS`, Docker, macOS or Linux), don't edit the committed `appsettings.json`. Override it in one of these ways instead:

- Create `backend/src/Enrollify.API/appsettings.Development.json` (it's git-ignored):

  ```json
  {
    "ConnectionStrings": {
      "DefaultConnection": "Server=localhost,1433;Database=EnrollifyDb;User Id=sa;Password=<your-password>;TrustServerCertificate=true;MultipleActiveResultSets=true"
    }
  }
  ```

- Or set the `ConnectionStrings__DefaultConnection` environment variable before running the API.

### 2. Start the API

```bash
cd backend
dotnet run --project src/Enrollify.API
```

- API: http://localhost:5221 (the `https` launch profile also serves https://localhost:7237)
- Swagger: http://localhost:5221/swagger
- Health check: http://localhost:5221/health

**The database is created for you.** Every time the API starts, it creates `EnrollifyDb` if it's missing, applies any pending EF Core migrations and seeds demo data. You don't need to run `dotnet ef` or any SQL scripts.

> **First run on an empty database: restart the API once.** The first start creates the first demo school and its core data. The super admin account, the second demo school and some per-school defaults (such as requirement templates and application form fields) are only added on the next start. Each seeding step checks what already exists, so restarting never duplicates data.

### 3. Start the frontend

```bash
cd enrollify.client
npm install
npm start
```

Open http://localhost:4200. In development the app calls the API at `http://localhost:5221/api` (set in [`src/environments/environment.ts`](enrollify.client/src/environments/environment.ts)).

### 4. Sign in with a demo account

| Role | School | Email | Password |
|---|---|---|---|
| Admin | Manila Science High School (`mshs`) | `admin@mshs.edu.ph` | `Admin123!` |
| Registrar | Manila Science High School (`mshs`) | `registrar@mshs.edu.ph` | `Registrar123!` |
| Admin | Quezon City Science High School (`qcshs`) | `admin@qcshs.edu.ph` | `Admin123!` |
| Super admin (all schools) | n/a | `super@enrollify.app` | `SuperAdmin123!` |

The `qcshs` and super admin accounts only exist after the second start (see step 2). These are demo passwords; never use them outside local development.

### Start over with a fresh database

Drop the `EnrollifyDb` database (for example in SQL Server Management Studio or Azure Data Studio), then start the API twice.

## Tests

```bash
# Backend: xUnit tests for the Application layer (they use EF Core's in-memory provider, no SQL Server needed)
cd backend
dotnet test

# Frontend: Karma + Jasmine
cd enrollify.client
npm test
```

## Database migrations

When you change an entity or its configuration, add a migration from `backend/`:

```bash
dotnet ef migrations add <Name> --project src/Enrollify.Infrastructure --startup-project src/Enrollify.API
```

It's applied automatically the next time the API starts. To apply it without starting the API:

```bash
dotnet ef database update --project src/Enrollify.Infrastructure --startup-project src/Enrollify.API
```

`dotnet ef` needs the EF Core tools: `dotnet tool install --global dotnet-ef`.

[`backend/database/schema.sql`](backend/database/schema.sql) is a leftover from the first commit and is out of date. Migrations are the source of truth for the schema.

## Before you write code

Read **[ONBOARDING.md](ONBOARDING.md)**. Start with section 2 on multi-tenancy: every query is filtered to the current school automatically, so never add your own `TenantId` filters.

## More docs

| Doc | What's in it |
|---|---|
| [ONBOARDING.md](ONBOARDING.md) | Architecture, multi-tenancy rules, how to add an endpoint, conventions and gotchas |
| [DEPLOYMENT.md](DEPLOYMENT.md) | Production settings, required environment variables, migrations at deploy time |
| [MVP-BACKLOG.md](MVP-BACKLOG.md) | Feature backlog |
| [docs/superpowers/specs/](docs/superpowers/specs/) | Design specs for each feature area |
| [enrollify.client/scripts/psgc/README.md](enrollify.client/scripts/psgc/README.md) | Refreshing the Philippine address (PSGC) lookup data |
