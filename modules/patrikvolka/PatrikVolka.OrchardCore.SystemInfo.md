---
title: PV System Info
slug: PatrikVolka.OrchardCore.SystemInfo
description:
  System tools for the Orchard Core admin, with application information, Orchard Core update check, maintenance mode with
  HTTP 503, and an NLog log viewer with optional AI explanation of log entries.
projectUrl: https://github.com/patrikvolka/PV.OrchardCore.SystemInfo
documentationUrl: https://github.com/patrikvolka/PV.OrchardCore.SystemInfo#readme
nuGetPackageId: PatrikVolka.OrchardCore.SystemInfo
tags:
  - logs
  - maintenance
  - updates
  - diagnostics
  - ai
author:
  name: Patrik Volka
  url: https://patrik-volka.cz
  imageUrl: https://avatars.githubusercontent.com/u/2351813
licenses: [MIT, BSD-3-Clause]
dependencies: ["OrchardCore.Autoroute", "PatrikVolka.OrchardCore.AI.Core"]
versions:
  - 3.0.1
pubDatetime: 2026-12-31T09:10:28Z
features:
  - id: PV.OrchardCore.SystemInfo
    name: System
    description: "Shows information about the running application in the admin: versions of the application, Orchard Core and .NET, the operating system, the database, tenants and enabled features. It is the base for the other System features and is available only in the default tenant."
    category: Utilities
  - id: PV.OrchardCore.SystemInfo.Updates
    name: System Updates
    description: "Checks for new stable versions of Orchard Core on nuget.org and preview versions on Cloudsmith, and shows them in the admin. It also adds a health check that reports a degraded status when an update is available or nuget.org cannot be reached. The feature is available only in the default tenant."
    category: Utilities
    dependencies:
      - PV.OrchardCore.SystemInfo
  - id: PV.OrchardCore.SystemInfo.Maintenance
    name: System Maintenance
    description: "Puts the website in maintenance mode while you upgrade it. Visitors get a built-in or custom maintenance page with HTTP status 503, while the admin stays available and users with the bypass permission see the site normally. The feature is available only in the default tenant."
    category: Utilities
    dependencies:
      - PV.OrchardCore.SystemInfo
      - OrchardCore.Autoroute
  - id: PV.OrchardCore.SystemInfo.Logs
    name: System Logs Viewer
    description: "Lets administrators browse NLog application logs in the admin without access to the server. Entries can be filtered or shown in a raw view, log files can be downloaded, and old files can be cleaned up automatically. It expects the default Orchard Core NLog configuration."
    category: Utilities
    dependencies:
      - PV.OrchardCore.SystemInfo
  - id: PV.OrchardCore.SystemInfo.Logs.AI
    name: System Logs AI Explanation
    description: "Explains a log entry using an AI model enabled in the AI Core module, directly from the log viewer. Email and IP addresses are masked before the entry is sent to the AI provider. The feature is optional and requires the PatrikVolka.OrchardCore.AI.Core package in the web project."
    category: Utilities
    dependencies:
      - PV.OrchardCore.SystemInfo.Logs
      - PV.OrchardCore.AI.Core
---

System tools for the Orchard Core admin. Each tool is a separate feature, available only in the default tenant:

- **System:** versions, operating system, database, tenants and enabled features
- **System Updates:** new stable and preview versions of Orchard Core, with a health check
- **System Maintenance:** HTTP 503 for visitors, with a built-in or custom page
- **System Logs Viewer:** filtering, raw view, download and automatic cleanup of NLog files
- **System Logs AI Explanation:** optional AI explanation of log entries, with email and IP addresses masked before sending

For the AI explanation, also add the `PatrikVolka.OrchardCore.AI.Core` package to the web project.

If other servers call your website, for example a payment gateway, list their paths in the configuration before you turn on [maintenance mode](https://github.com/patrikvolka/PV.OrchardCore.SystemInfo#maintenance-mode).

The module is based on [OrchardCoreContrib.System](https://github.com/OrchardCoreContrib/OrchardCoreContrib.Modules/tree/main/src/OrchardCoreContrib.System). The derived parts are licensed under BSD-3-Clause.

See the [administrator guide](https://github.com/patrikvolka/PV.OrchardCore.SystemInfo/blob/main/GUIDE.md) and the [developer documentation](https://github.com/patrikvolka/PV.OrchardCore.SystemInfo#readme).
