---
title: Lombiq Tenants Management
slug: Lombiq.Hosting.Tenants.Management
description:
  Sets restrictions on tenant creation, hides recipes from the setup screen, and adds a shell settings editor to the
  tenant editor.
projectUrl: https://github.com/Lombiq/Hosting-Tenants
documentationUrl: https://github.com/Lombiq/Hosting-Tenants/blob/dev/Lombiq.Hosting.Tenants.Management/Readme.md
nuGetPackageId: Lombiq.Hosting.Tenants.Management
tags:
  - Multi-tenancy
  - SaaS
  - Tenants
author:
  name: Lombiq Technologies
  url: https://lombiq.com/
  imageUrl: https://avatars.githubusercontent.com/u/8158177
licenses: [BSD-3-Clause]
dependencies: ["OrchardCore.Tenants", "OrchardCore.Setup"]
versions:
  - 1.x
  - 2.x
  - 3.x
pubDatetime: 2026-12-07T12:00:00Z
features:
  - id: Lombiq.Hosting.Tenants.Management.ForbiddenTenantNames
    name: "Lombiq Hosting - Tenants Management Forbidden Tenant Names"
    description: "Available only on the Default tenant. Lets you configure a list of host names in appsettings.json that cannot be used when creating a tenant, for example to reserve names used by your own services and prevent customers from claiming them."
    category: Hosting
    dependencies:
      - OrchardCore.Tenants
  - id: Lombiq.Hosting.Tenants.Management.HideRecipesFromSetup
    name: "Lombiq Hosting - Tenants Management Hide Recipes From Setup"
    description: "Hides recipes with configurable tags (by default `HiddenFromSetupScreen`) from the setup screen of tenants. The hidden recipes are still available from the Default tenant's admin UI and can still be used with the Auto Setup feature."
    category: Hosting
    dependencies:
      - OrchardCore.Setup
  - id: Lombiq.Hosting.Tenants.Management.ShellSettingsEditor
    name: "Lombiq Hosting - Tenants Management Shell Settings Editor"
    description: "Available only on the Default tenant. Adds a shell settings editor to the tenant editor page where you can set tenant-level values that are not already present in the tenant's shell settings. Only the settings added from this editor are displayed there."
    category: Hosting
    dependencies:
      - OrchardCore.Tenants
---
With the help of this module, you can set restrictions on tenant creation and set tenant-level shell settings in the tenant editor.

## Features

- **Lombiq Hosting - Tenants Management Forbidden Tenant Names** (`Lombiq.Hosting.Tenants.Management.ForbiddenTenantNames`)
- **Lombiq Hosting - Tenants Management Hide Recipes From Setup** (`Lombiq.Hosting.Tenants.Management.HideRecipesFromSetup`)
- **Lombiq Hosting - Tenants Management Shell Settings Editor** (`Lombiq.Hosting.Tenants.Management.ShellSettingsEditor`)
