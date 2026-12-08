---
title: Lombiq Build Version Display
slug: Lombiq.Hosting.BuildVersionDisplay
description:
  Displays the build version (the .NET assembly version or other) and the Orchard Core version on the admin dashboard
  of the Default tenant, optionally with a link to the CI build that produced it.
projectUrl: https://github.com/Lombiq/Hosting-Build-Version-Display
documentationUrl: https://github.com/Lombiq/Hosting-Build-Version-Display
nuGetPackageId: Lombiq.Hosting.BuildVersionDisplay
tags:
  - Hosting
  - Build version
  - Deployment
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
  - id: Lombiq.Hosting.BuildVersionDisplay
    name: "Lombiq Hosting - Build Version Display"
    description: "Shows the app's build version and the Orchard Core and .NET versions on the dashboard of the Default tenant, so you can see at a glance what is deployed to an environment. Pass `BuildVersionDisplay_BuildUrl` during `dotnet build` to also link to the CI build page."
    category: Hosting
---
Displays the build version (i.e. .NET assembly version or other) on the admin of the `Default` tenant. This is useful to see at a glance which version of the app is deployed to the given environment. You can also display a link to the CI build's page by passing the `BuildVersionDisplay_BuildUrl` property to `dotnet build`.

The feature can only be enabled on the `Default` tenant.
