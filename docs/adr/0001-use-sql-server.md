# ADR 0001: Use SQL Server for data storage

Status: Accepted
Date: 2026-12-02

## Context

DispatchTracker stores customers, vans, drivers, runs, deliveries, invoices and payments. The requirements that affect the choice of database are:

- Money amounts must be exact decimals.
- Relationships between records must be enforced with foreign keys.
- The schema will change many times, so migrations must work reliably.
- The application is developed on Windows with Visual Studio.
- The intended deployment target is Azure (App Service with Azure SQL Database).
- Business rules are plain C# classes and are unit tested without a database. Only the data access layer needs a real database to test against.

## Decision

Use SQL Server through the EF Core SQL Server provider.

- Local development: SQL Server LocalDB, which ships with Visual Studio.
- Deployment: Azure SQL Database, which is compatible with SQL Server.
- Tests: unit tests for business rules do not touch the database. Integration tests, added later, will run against a real SQL Server instance.

## Alternatives considered

SQLite
- Pros: no setup, a single file, cross-platform.
- Cons: behaves differently from the deployment target for decimal values, has more limited schema changes in migrations, and offers little concurrency. Passing tests would say less about how the application behaves in production.
- Verdict: good for quick experiments, rejected as the main database.

PostgreSQL
- Pros: strong, free, cross-platform.
- Cons: does not match the SQL Server and Azure SQL target, and adds tooling for no benefit to this project.
- Verdict: rejected for now. EF Core makes a later move possible, though not free.

EF Core InMemory provider
- Cons: does not enforce relational constraints, so tests could pass for code that fails against a real database.
- Verdict: rejected.

## Consequences

Positive
- Development and deployment use the same database engine and the same decimal behaviour.
- Migrations are written and tested against the engine that will run in production.

Negative
- LocalDB is Windows only. Developers on macOS or Linux would need a SQL Server container.
- SQL Server is heavier than SQLite.
- Integration tests in CI will need a SQL Server service container.

Revisit this decision if the deployment target moves away from Azure or SQL Server, or if cross-platform development becomes a requirement.
