---
title: Lombiq Tenants Features Guard
slug: Lombiq.Hosting.Tenants.FeaturesGuard
description:
  Makes it possible to conditionally enable and keep enabled, or entirely prevent enabling, configurable sets of
  features on tenants.
projectUrl: https://github.com/Lombiq/Hosting-Tenants
documentationUrl: https://github.com/Lombiq/Hosting-Tenants/blob/dev/Lombiq.Hosting.Tenants.FeaturesGuard/Readme.md
nuGetPackageId: Lombiq.Hosting.Tenants.FeaturesGuard
tags:
  - Multi-tenancy
  - SaaS
  - Features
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
  - id: Lombiq.Hosting.Tenants.FeaturesGuard
    name: "Lombiq Hosting - Tenants Features Guard"
    description: "Enables features on tenants depending on the status of other features, keeps them enabled, or prevents enabling them at all, based on configuration in appsettings.json or Program. Ready-made helpers cover common cases like Azure Storage for Media and Elasticsearch for search."
    category: Hosting
---
A module that makes it possible to conditionally enable and conditionally keep enabled, or entirely prevent enabling, configurable sets of features on tenants.

Configure it in _appsettings.json_ or from `Program` with the `ConfigureFeaturesGuard()` extension methods. Enable the module on both the Default tenant and the user tenants.
