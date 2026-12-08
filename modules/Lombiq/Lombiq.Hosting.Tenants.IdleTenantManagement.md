---
title: Lombiq Tenants Idle Tenant Management
slug: Lombiq.Hosting.Tenants.IdleTenantManagement
description:
  Shuts down tenants that didn't receive any requests for a configurable time, freeing up resources and increasing
  site density.
projectUrl: https://github.com/Lombiq/Hosting-Tenants
documentationUrl: https://github.com/Lombiq/Hosting-Tenants/blob/dev/Lombiq.Hosting.Tenants.IdleTenantManagement/Readme.md
nuGetPackageId: Lombiq.Hosting.Tenants.IdleTenantManagement
tags:
  - Multi-tenancy
  - SaaS
  - Performance
author:
  name: Lombiq Technologies
  url: https://lombiq.com/
  imageUrl: https://avatars.githubusercontent.com/u/8158177
licenses: [BSD-3-Clause]
versions:
  - 1.x
  - 2.x
  - 3.x
pubDatetime: 2026-12-07T12:00:00Z
features:
  - id: Lombiq.Hosting.Tenants.IdleTenantManagement.ShutDownIdleTenants
    name: "Lombiq Hosting - Tenants Idle Tenant Management Shut Down Idle Tenants"
    description: "Shuts down tenants that don't receive requests for a configured amount of time to conserve computing resources. The maximum idle time is set in the app configuration, globally or per tenant, and setting it to 0 turns it off, for example for the Default tenant."
    category: Hosting
---
With the help of this module, you can make sure that a tenant that didn't receive any requests for a configurable time shuts down. This frees up resources and thus increases site density.

The maximum idle time can be set in _appsettings.json_, with one global value by default and optional per-tenant values.
