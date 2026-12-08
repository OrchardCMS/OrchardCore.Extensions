---
title: Lombiq Tenants Media Storage Management
slug: Lombiq.Hosting.Tenants.MediaStorageManagement
description:
  Sets a maximum Media Library storage quota for each tenant.
projectUrl: https://github.com/Lombiq/Hosting-Tenants
documentationUrl: https://github.com/Lombiq/Hosting-Tenants/blob/dev/Lombiq.Hosting.Tenants.MediaStorageManagement/Readme.md
nuGetPackageId: Lombiq.Hosting.Tenants.MediaStorageManagement
tags:
  - Multi-tenancy
  - SaaS
  - Media
  - Quota
author:
  name: Lombiq Technologies
  url: https://lombiq.com/
  imageUrl: https://avatars.githubusercontent.com/u/8158177
licenses: [BSD-3-Clause]
dependencies: ["OrchardCore.Media", "OrchardCore.DisplayManagement", "OrchardCore.ResourceManagement"]
versions:
  - 1.x
  - 2.x
  - 3.x
pubDatetime: 2026-12-07T12:00:00Z
features:
  - id: Lombiq.Hosting.Tenants.MediaStorageManagement
    name: "Lombiq Hosting - Tenants Media Storage Management Quota Management"
    description: "Limits the Media Library storage space of each tenant. The default quota is 1 GB, and you can change it in bytes from an environment variable or appsettings.json, globally or per tenant, so a single tenant can't fill up the shared storage."
    category: Hosting
    dependencies:
      - OrchardCore.Media
      - OrchardCore.DisplayManagement
      - OrchardCore.ResourceManagement
---
With the help of this module, you can restrict the maximum media storage space per tenant. The default is 1 GB, configurable globally or per tenant.
