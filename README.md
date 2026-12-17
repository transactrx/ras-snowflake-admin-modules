# ras-snowflake-admin-modules

Shared Terraform modules for the five `ras-snowflake-admin-*` projects that administer Snowflake EAST (users,
access, serviceaccounts, platform, security). They replaced `SnowflakeWHAdministration`, which is being retired.

## Modules

| Module | What it creates | Used by |
|---|---|---|
| [snowflake_administration](./snowflake_administration) | Account-level objects from HCL maps: users, service users, account and database roles and their grants, warehouses, compute pools, resource monitors, storage / e-mail / notification integrations, alerts, JavaScript and SQL procedures. Every map is optional, so each project passes only what it owns | all five |
| [backfill](./backfill) | Chunked, resumable backfill framework: control table, run log, status view, lifecycle procedures; one task per backfill at run time | platform (`ACCOUNT_OPERATIONS_DEV/PROD.BACKFILL`) |

Which map each project passes:

| Project | `snowflake_administration` inputs |
|---|---|
| users | `transactRxUsers` (people) |
| access | `transactRxRoles`, `transactRxDatabaseRoles` |
| serviceaccounts | `transactRxServiceAccounts`, `transactRxRoles`, `transactRxWarehouses`, `transactRxComputePools`, `transactRxDatabaseRoles`, `transactRxMonitors` |
| platform | `transactRxAlerts`, `transactRxProcedures`, `transactRxSqlProcedures`, `transactRxEmailIntegrations`, `transactRxNotificationIntegrations`, `transactRxStorageIntegrations`, `transactRxUsers` (one user) |
| security | `transactRxUsers` (empty); everything else in Security is a standalone resource |

## How a change ships

All five projects pin **`?ref=Production`** (since 2026-12-17), so merging this repo's `Production` branch changes
what all five plan. Releases are still tagged, so a change can be tested at its tag first:

1. PR to `Development`. Every folder under `snowflake_administration/examples/` must `terraform validate` with no
   errors and no warnings, and pass the mocked `terraform test`.
2. Tag the release (`<module>-v<MAJOR>.<MINOR>.<PATCH>`; tags are protected and never moved).
3. Test it: on a feature branch of one project, pin `?ref=<the new tag>` and check its plan (do not merge that pin).
4. Promote `Development` → `Production` here.
5. Re-run the latest `Development` plan in **all five** projects. Each must read `No changes.` (or exactly the change
   the release meant). Don't promote here while a project has a handoff in flight.

```hcl
module "snowflake_administration" {
  source = "git::https://github.com/transactrx/ras-snowflake-admin-modules.git//snowflake_administration?ref=Production"
  # ...
}
```

- **The repo stays public.** CI downloads modules without a token. Never commit secrets or account-specific values.
- **For local work**, point `source` at the folder: `../ras-snowflake-admin-modules/snowflake_administration`.

## Relationship to SnowflakeWHAdministration-Modules

`SnowflakeWHAdministration-Modules` is a **separate, live library** used by the `ras-datawarehouse-*` repos: its
`tagging` module tags PHI / PII columns, and some repos still pin its older `backfill` copy for per-repo installs.
It is not part of the SWA retirement and must not be archived with it. The central backfill framework uses
`backfill` here (moved at `backfill-v1.2.0`, 2026-12-11).

`snowflake_administration` started as a copy of `SnowflakeWHAdministration/snowflake_administration` at `c501207`
and deliberately differs from it: no password support, every input optional. See its README.
