# AGENTS.md

Guidance for AI coding agents (Claude Code, etc.) when working in this repository.

## Overview

Go 1.27.1 module template for creating new Go modules with best practices: a single User entity showing the standard adapter → service → infra/dao → domain/model layering, Gin, SQLite via `dbsqlx` — raw SQL. `main.go` is the composition root, and the schema lives in `config/schema_sqlite.sql`, managed independently.

## Commands

```bash
go build
go test ./...
swag init   # regenerate Swagger docs
```

## Non-obvious things

- `infra/dao/user_dao_impl.go`'s `GetList` builds its `ORDER BY`/`LIMIT`/`OFFSET` clause via `pagestr := dbsqlx.SortSql(&listPara.PageParameter) + dbsqlx.PageSql(&listPara.PageParameter)` before the `Rebind` calls — copy this shape when adding a new entity's DAO to a project generated from this template. `infra/dao/user_dao_impl_test.go`'s `TestUserDao_GetList_Pagination` covers both `Limit` capping the returned page (while `Total` still reflects the full match count) and `Sort`/`Direction` reordering results.
- The template's only endpoint (`GET /usrapi/v1/users/list`) is public, to keep the reference example minimal — `adapter/user_restful_api.go` still has a `// Need JWT authorization.` comment above the route group with no `.Use(token.Authenticate())` actually attached. That comment is stale, not a sign the middleware is missing by accident.
- **Error handling follows `safeerror` (common-library-golang).** The dao returns raw errors (`safeerror.Classify` maps `sql.ErrNoRows` → `NOT_FOUND`, SQLSTATE errors → `DATABASE`/`CONFLICT`); the service passes them up unchanged and builds its own business errors with the constructors (`safeerror.Conflict(msg, nil)`, …); the adapter sends every error response through `libGin.Respond(c, err)` and checks input with `libGin.Bind`/`libGin.Validate`. Never put `err.Error()` into a response, and never log an error that is returned — `Respond` logs it once.
- `config/schema_sqlite.sql` holds both the `users` table DDL and 2 seed rows (Tom/Jerry) — it isn't applied automatically, so it must be run manually against `data/sqlite.db` before starting the app. `infra/dao/user_dao_impl_test.go` doesn't use this file; it seeds its own in-memory SQLite rows directly, against a matching schema.
