# ras-snowflake-admin-modules

Shared Terraform modules for the `ras-snowflake-admin-*` projects: security, access, workloads, users and platform. These projects were split out of `SnowflakeWHAdministration`; the plan is in `SnowflakeWHAdministration/docs/refactor_plan/`.

**Next release** `snowflake_administration-v2.4.0` adds procedure and function signatures to account-role grants. After tagging, `ras-snowflake-admin-access` should bump its pin to use this feature. See the [module release notes](./snowflake_administration/README.md).

## Modules

| Module | What it does | Used by |
|---|---|---|
| [snowflake_administration](./snowflake_administration) | Account-level objects from HCL maps: users, service accounts, account and database roles, warehouses, compute pools, monitors, integrations, alerts, procedures. Every map is optional, so each project passes only what it owns | users, access, workloads, security, platform |
| [backfill](./backfill) | Chunked, resumable backfill framework: control table, run log, status view, lifecycle procedures; one task per backfill at run time. Moved from `SnowflakeWHAdministration-Modules` at `backfill-v1.2.0` | platform (ACCOUNT_OPERATIONS_DEV/PROD) |

## Using a module

```hcl
module "snowflake_administration" {
  source = "git::https://github.com/transactrx/ras-snowflake-admin-modules.git//snowflake_administration?ref=snowflake_administration-v2.0.0"
  # ...
}
```

- **Pin a tag, never `main`.** Tags are per module, `<module>-v<MAJOR>.<MINOR>.<PATCH>`, so one module can release without moving the others.
- **The repo must stay public.** CI downloads modules without a token, as it does for `DataIngestionS3ToSnowflake`.
- **For local work**, point `source` at the folder: `../ras-snowflake-admin-modules/snowflake_administration`.

## Relationship to SnowflakeWHAdministration-Modules

`SnowflakeWHAdministration-Modules` keeps the `tagging` and `task` modules used by the `ras-datawarehouse-*` repos. Its `backfill` module moved here at `backfill-v1.2.0` (2026-12-11); SnowflakeWHAdministration pins the old copy (`backfill-v1.1.0`) until Platform adopts its deployments. It was not renamed, so those repos are unaffected. `snowflake_administration` here started as a copy of `SnowflakeWHAdministration/snowflake_administration` at commit `c501207`. It deliberately differs from that copy (no password support, optional inputs); see its README. `SnowflakeWHAdministration` still uses its own copy.
