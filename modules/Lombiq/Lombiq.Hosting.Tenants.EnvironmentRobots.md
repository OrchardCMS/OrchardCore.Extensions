---
title: Lombiq Tenants Environment Robots
slug: Lombiq.Hosting.Tenants.EnvironmentRobots
description:
  Prevents search bots from indexing non-production environments by adding a robots meta tag and an `X-Robots-Tag`
  response header with `noindex, nofollow` values.
projectUrl: https://github.com/Lombiq/Hosting-Tenants
documentationUrl: https://github.com/Lombiq/Hosting-Tenants/blob/dev/Lombiq.Hosting.Tenants.EnvironmentRobots/Readme.md
nuGetPackageId: Lombiq.Hosting.Tenants.EnvironmentRobots
tags:
  - Multi-tenancy
  - SaaS
  - SEO
  - Robots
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
  - id: Lombiq.Hosting.Tenants.EnvironmentRobots
    name: "Lombiq Hosting - Tenants Environment Robots"
    description: "Adds an `X-Robots-Tag: noindex, nofollow` header and a matching robots meta tag to responses of non-production apps, so staging and test sites don't end up in search results. By default it uses the hosting environment name, and the `IsProduction` option can override that."
    category: Hosting
---
A module that prevents search bots from indexing non-production environments. Watch a demo video of it from the Orchard Community Meeting [here](https://youtu.be/Rp3ao2ZbNRs).

Whether an app counts as production comes from `IHostEnvironment.IsProduction()` by default, and you can override it with the `IsProduction` option in the app configuration.
