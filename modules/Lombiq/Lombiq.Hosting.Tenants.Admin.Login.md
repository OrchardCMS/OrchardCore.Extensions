---
title: Lombiq Tenants Admin Login
slug: Lombiq.Hosting.Tenants.Admin.Login
description:
  Lets you log in from the Default tenant's admin dashboard to any other tenant as an administrator, without creating
  your own user on each tenant.
projectUrl: https://github.com/Lombiq/Hosting-Tenants
documentationUrl: https://github.com/Lombiq/Hosting-Tenants/blob/dev/Lombiq.Hosting.Tenants.Admin.Login/Readme.md
nuGetPackageId: Lombiq.Hosting.Tenants.Admin.Login
tags:
  - Multi-tenancy
  - SaaS
  - Login
author:
  name: Lombiq Technologies
  url: https://lombiq.com/
  imageUrl: https://avatars.githubusercontent.com/u/8158177
licenses: [BSD-3-Clause]
dependencies: ["OrchardCore.Tenants"]
versions:
  - 1.x
  - 2.x
  - 3.x
pubDatetime: 2026-12-07T12:00:00Z
features:
  - id: Lombiq.Hosting.Tenants.Admin.Login
    name: "Lombiq Hosting - Tenants Admin Login"
    description: "Available only on the Default tenant. Adds a button to the tenant editor page that logs you in to the selected tenant as an administrator and opens its admin dashboard. Only users with the `LoginAsAdmin` permission see the button, which is granted to Administrators by default."
    category: Hosting
    dependencies:
      - OrchardCore.Tenants
  - id: Lombiq.Hosting.Tenants.Admin.Login.SubTenant
    name: "Lombiq Hosting - Tenants Admin Login Sub-tenant"
    description: "Always enabled on the tenants that have the module. Provides the endpoint that authenticates a request coming from the Default tenant as an administrator user. You can only log in from the Default tenant to tenants where this feature is enabled."
    category: Hosting
---
With the help of this module, you can log in from the Default tenant's admin dashboard to any other tenant as an administrator user. This is useful if you manage a lot of customer tenants and don't want to create individual logins for each of them.

Login only works if the tenant has a user with the Administrator role.

## Features

- **Lombiq Hosting - Tenants Admin Login** (`Lombiq.Hosting.Tenants.Admin.Login`)
- **Lombiq Hosting - Tenants Admin Login Sub-tenant** (`Lombiq.Hosting.Tenants.Admin.Login.SubTenant`)
