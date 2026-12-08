---
title: Lombiq Tenants Health Checks
slug: Lombiq.Hosting.Tenants.HealthChecks
description:
  Adds tenant-aware improvements to Orchard Core's Health Checks module, like listing unhealthy tenants on the Default
  tenant's admin and running health checks periodically in the background.
projectUrl: https://github.com/Lombiq/Hosting-Tenants
documentationUrl: https://github.com/Lombiq/Hosting-Tenants/blob/dev/Lombiq.Hosting.Tenants.HealthChecks/Readme.md
nuGetPackageId: Lombiq.Hosting.Tenants.HealthChecks
tags:
  - Multi-tenancy
  - SaaS
  - Health checks
  - Monitoring
author:
  name: Lombiq Technologies
  url: https://lombiq.com/
  imageUrl: https://avatars.githubusercontent.com/u/8158177
licenses: [BSD-3-Clause]
dependencies: ["OrchardCore.HealthChecks"]
versions:
  - 3.x
pubDatetime: 2026-12-07T12:00:00Z
features:
  - id: Lombiq.Hosting.Tenants.HealthChecks.AllTenants
    name: "Lombiq Hosting - Tenants Health Checks - All Tenants"
    description: "Health check functionality for every tenant. The tenant's health checks are triggered periodically from a background task, and unhealthy results are reported to the Default tenant. For reliable results, enable it for the whole application with `EnableTenantHealthChecks`."
    category: Hosting
    dependencies:
      - OrchardCore.HealthChecks
  - id: Lombiq.Hosting.Tenants.HealthChecks.DefaultTenant
    name: "Lombiq Hosting - Tenants Health Checks - Default Tenant"
    description: "Available only on the Default tenant. Logs the tenants that are detected as unhealthy, and in turn marks the Default tenant as unhealthy too, so a single health check endpoint tells you whether any tenant of the application has a problem."
    category: Hosting
    dependencies:
      - OrchardCore.HealthChecks
  - id: Lombiq.Hosting.Tenants.HealthChecks.Admin
    name: "Lombiq Hosting - Tenants Health Checks - Admin Features"
    description: "Available only on the Default tenant. Adds an admin page under Multi-tenancy -> Health Checks that lists the unhealthy tenants, so you can see which tenants need attention without checking each of them one by one."
    category: Hosting
    dependencies:
      - Lombiq.Hosting.Tenants.HealthChecks.DefaultTenant
---
A module that adds tenant-aware features to Orchard Core's [Health Checks module](https://docs.orchardcore.net/en/main/reference/modules/HealthChecks/).

Some features depend on being always enabled, so the recommended setup is calling `EnableTenantHealthChecks()` inside `AddOrchardCms()` in _Program.cs_.

## Features

- **Lombiq Hosting - Tenants Health Checks - All Tenants** (`Lombiq.Hosting.Tenants.HealthChecks.AllTenants`)
- **Lombiq Hosting - Tenants Health Checks - Default Tenant** (`Lombiq.Hosting.Tenants.HealthChecks.DefaultTenant`)
- **Lombiq Hosting - Tenants Health Checks - Admin Features** (`Lombiq.Hosting.Tenants.HealthChecks.Admin`)
