---
title: Lombiq Tenants Maintenance
slug: Lombiq.Hosting.Tenants.Maintenance
description:
  Runs maintenance tasks on tenants, such as updating URLs, cleaning up users or rebuilding search indexes after
  copying a production database to staging, and lets you add your own tasks.
projectUrl: https://github.com/Lombiq/Hosting-Tenants
documentationUrl: https://github.com/Lombiq/Hosting-Tenants/blob/dev/Lombiq.Hosting.Tenants.Maintenance/Readme.md
nuGetPackageId: Lombiq.Hosting.Tenants.Maintenance
tags:
  - Multi-tenancy
  - SaaS
  - Maintenance
  - Staging
author:
  name: Lombiq Technologies
  url: https://lombiq.com/
  imageUrl: https://avatars.githubusercontent.com/u/8158177
licenses: [BSD-3-Clause]
dependencies: ["OrchardCore.Users", "OrchardCore.Elasticsearch", "OrchardCore.Media", "OrchardCore.Tenants", "OrchardCore.ContentFields", "OrchardCore.Contents"]
versions:
  - 1.x
  - 2.x
  - 3.x
pubDatetime: 2026-12-07T12:00:00Z
features:
  - id: Lombiq.Hosting.Tenants.Maintenance
    name: "Lombiq Hosting - Tenants Maintenance"
    description: "The core functionality required to execute maintenance tasks on tenants, available on any tenant. The other features of the module build on it, and you can add your own maintenance tasks by implementing `IMaintenanceProvider` and registering it as a service."
    category: Hosting
  - id: Lombiq.Hosting.Tenants.Maintenance.UpdateSiteUrl
    name: "Lombiq Hosting - Tenants Maintenance Update Site URL"
    description: "A maintenance task that updates the base URL of the site in the site settings based on the app configuration. Useful when the production database is copied to staging and the site would otherwise keep pointing to the production URL."
    category: Maintenance
    dependencies:
      - Lombiq.Hosting.Tenants.Maintenance
  - id: Lombiq.Hosting.Tenants.Maintenance.UpdateShellRequestUrls
    name: "Lombiq Hosting - Tenants Maintenance Update Shell Request URLs"
    description: "A maintenance task that updates the request URLs in each tenant's shell settings based on the app configuration, for example after the production database is copied to staging. It runs only on the Default tenant, which manages the other tenants' settings."
    category: Maintenance
    dependencies:
      - Lombiq.Hosting.Tenants.Maintenance
  - id: Lombiq.Hosting.Tenants.Maintenance.AddAdministratorRoleToUsersWithRole
    name: "Lombiq Hosting - Tenants Maintenance Add Administrator Role to Users With Role"
    description: "A maintenance task that adds the Administrator role to users who have a role set in the app configuration. Useful, for example, when the production database is copied to staging and the team needs administrator access to the staging copy."
    category: Maintenance
    dependencies:
      - Lombiq.Hosting.Tenants.Maintenance
      - OrchardCore.Users
  - id: Lombiq.Hosting.Tenants.Maintenance.RemoveUsers
    name: "Lombiq Hosting - Tenants Maintenance Remove Users"
    description: "A maintenance task that removes users with the configured email domain from the database. Useful if you have Azure AD enabled in production and reset staging to the production database, where those external logins would otherwise cause errors."
    category: Maintenance
    dependencies:
      - Lombiq.Hosting.Tenants.Maintenance
  - id: Lombiq.Hosting.Tenants.Maintenance.ChangeUserSensitiveContent
    name: "Lombiq Hosting - Tenants Maintenance Change User Sensitive Content"
    description: "A maintenance task that depersonalizes user data by replacing user names, email addresses and passwords with realistic but random values. It only runs on the tenants listed in its configuration, so personal data doesn't leak into non-production copies."
    category: Maintenance
    dependencies:
      - Lombiq.Hosting.Tenants.Maintenance
  - id: Lombiq.Hosting.Tenants.Maintenance.DeleteOrRebuildElasticsearchIndices
    name: "Lombiq Hosting - Tenants Maintenance Delete or Rebuild Elasticsearch Indexes"
    description: "Contains a maintenance task that deletes all Elasticsearch indexes related to the tenant that is being activated, and another one that rebuilds them. Useful when a database copy would otherwise point to indexes that belong to another environment."
    category: Maintenance
    dependencies:
      - Lombiq.Hosting.Tenants.Maintenance
      - OrchardCore.Elasticsearch
  - id: Lombiq.Hosting.Tenants.Maintenance.DeleteElasticsearchIndicesBeforeSetup
    name: "Lombiq Hosting - Tenants Maintenance Delete Elasticsearch Indexes Before Setup"
    description: "Adds a middleware that deletes all Elasticsearch indexes related to the tenant before the tenant setup, so a recipe can create the indexes from scratch during setup. Add it as a setup feature with `AddSetupFeatures()`, since setup features are only enabled before setup."
    category: Maintenance
  - id: Lombiq.Hosting.Tenants.Maintenance.PurgeMediaCache
    name: "Lombiq Hosting - Tenants Maintenance Purge Media Cache"
    description: "A maintenance task that purges the local cache of remote Media files under the app's wwwroot folder. This prevents serving stale assets after production-staging swaps, when the cached files no longer match the remote storage."
    category: Maintenance
    dependencies:
      - Lombiq.Hosting.Tenants.Maintenance
      - OrchardCore.Media
  - id: Lombiq.Hosting.Tenants.Maintenance.UpdateEnabledFeatures
    name: "Lombiq Hosting - Tenants Maintenance Update Enabled Features"
    description: "A maintenance task that updates the enabled features of a tenant based on the app configuration, available on any tenant. Use it to enable or disable features across environments or tenants from configuration instead of by hand on each admin."
    category: Maintenance
  - id: Lombiq.Hosting.Tenants.Maintenance.StaggeredTenantWakeUp
    name: "Lombiq Hosting - Tenants Maintenance Staggered Tenant Wake-up"
    description: "Available only on the Default tenant. Adds an admin page under Multi-Tenancy > Staggered Tenant Wake Up that starts all tenants' shells in a staggered way, so migrations and maintenance tasks run everywhere without starting each tenant manually or overloading the server."
    category: Maintenance
    dependencies:
      - Lombiq.Hosting.Tenants.Maintenance
      - OrchardCore.Tenants
      - OrchardCore.ContentFields
      - OrchardCore.Contents
---
With the help of this module you can execute maintenance tasks on tenants. These tasks can be anything that you want to run on tenants, like updating the tenants' URLs based on the app configuration. Most of the built-in tasks help after copying a production database to a staging environment.

Add your own tasks by implementing `IMaintenanceProvider`.

## Features

- **Lombiq Hosting - Tenants Maintenance** (`Lombiq.Hosting.Tenants.Maintenance`)
- **Lombiq Hosting - Tenants Maintenance Update Site URL** (`Lombiq.Hosting.Tenants.Maintenance.UpdateSiteUrl`)
- **Lombiq Hosting - Tenants Maintenance Update Shell Request URLs** (`Lombiq.Hosting.Tenants.Maintenance.UpdateShellRequestUrls`)
- **Lombiq Hosting - Tenants Maintenance Add Administrator Role to Users With Role** (`Lombiq.Hosting.Tenants.Maintenance.AddAdministratorRoleToUsersWithRole`)
- **Lombiq Hosting - Tenants Maintenance Remove Users** (`Lombiq.Hosting.Tenants.Maintenance.RemoveUsers`)
- **Lombiq Hosting - Tenants Maintenance Change User Sensitive Content** (`Lombiq.Hosting.Tenants.Maintenance.ChangeUserSensitiveContent`)
- **Lombiq Hosting - Tenants Maintenance Delete or Rebuild Elasticsearch Indexes** (`Lombiq.Hosting.Tenants.Maintenance.DeleteOrRebuildElasticsearchIndices`)
- **Lombiq Hosting - Tenants Maintenance Delete Elasticsearch Indexes Before Setup** (`Lombiq.Hosting.Tenants.Maintenance.DeleteElasticsearchIndicesBeforeSetup`)
- **Lombiq Hosting - Tenants Maintenance Purge Media Cache** (`Lombiq.Hosting.Tenants.Maintenance.PurgeMediaCache`)
- **Lombiq Hosting - Tenants Maintenance Update Enabled Features** (`Lombiq.Hosting.Tenants.Maintenance.UpdateEnabledFeatures`)
- **Lombiq Hosting - Tenants Maintenance Staggered Tenant Wake-up** (`Lombiq.Hosting.Tenants.Maintenance.StaggeredTenantWakeUp`)
