---
title: Lombiq Media Theme Bridge
slug: Lombiq.Hosting.MediaTheme.Bridge
description:
  Provides the processing logic for Lombiq Hosting - Media Theme, which lets you host a theme's templates and assets
  in the Orchard Core Media Library.
projectUrl: https://github.com/Lombiq/Hosting-Media-Theme
documentationUrl: https://github.com/Lombiq/Hosting-Media-Theme
nuGetPackageId: Lombiq.Hosting.MediaTheme.Bridge
tags:
  - Media
  - Theming
  - SaaS
  - Hosting
author:
  name: Lombiq Technologies
  url: https://lombiq.com/
  imageUrl: https://avatars.githubusercontent.com/u/8158177
licenses: [BSD-3-Clause]
dependencies: ["OrchardCore.Deployment", "OrchardCore.Media", "Lombiq.HelpfulExtensions.GoogleTag"]
versions:
  - 1.x
  - 2.x
  - 3.x
pubDatetime: 2026-12-07T12:00:00Z
features:
  - id: Lombiq.Hosting.MediaTheme.Bridge
    name: "Lombiq Hosting - Media Theme Bridge"
    description: "Enables the core logic required for hosting a theme in the Media Library, where shape templates and assets live in the _MediaTheme folder. The Lombiq.Hosting.MediaTheme theme bootstraps this logic, so add both packages and activate the theme to use it."
    category: Hosting
    dependencies:
      - OrchardCore.Deployment
      - OrchardCore.Media
      - Lombiq.HelpfulExtensions.GoogleTag
---
The module behind [Lombiq Hosting - Media Theme](https://github.com/Lombiq/Hosting-Media-Theme). Add both the `Lombiq.Hosting.MediaTheme` and `Lombiq.Hosting.MediaTheme.Bridge` NuGet packages to your web project, then set Media Theme as the active site theme.
