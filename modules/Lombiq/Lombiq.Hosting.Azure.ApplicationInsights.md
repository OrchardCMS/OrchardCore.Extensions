---
title: Lombiq Azure Application Insights
slug: Lombiq.Hosting.Azure.ApplicationInsights
description:
  Integrates Azure Application Insights telemetry collection into Orchard Core, enriching requests, page views,
  exceptions, logs, dependency calls and background task runs with Orchard-specific details like the tenant and user.
projectUrl: https://github.com/Lombiq/Orchard-Azure-Application-Insights
documentationUrl: https://github.com/Lombiq/Orchard-Azure-Application-Insights
nuGetPackageId: Lombiq.Hosting.Azure.ApplicationInsights
tags:
  - Azure
  - Application Insights
  - Telemetry
  - Monitoring
  - Hosting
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
  - id: Lombiq.Hosting.Azure.ApplicationInsights
    name: "Lombiq Hosting - Azure Application Insights"
    description: "Collects Azure Application Insights telemetry: server-side requests, client-side page views, exceptions, log entries, dependency calls like web requests and database queries, and background task executions. Telemetry is enriched with the user, tenant (shell) name, user agent and IP address."
    category: Hosting
---
This module integrates [Azure Application Insights](https://learn.microsoft.com/en-us/azure/azure-monitor/app/app-insights-overview) telemetry into Orchard Core. Install the module, configure the connection string in a configuration source like _appsettings.json_ as you normally would for Application Insights, and register it in your app's startup.

Besides the usual Application Insights data, it records background task executions and adds Orchard-specific details like the user and tenant to all telemetry. Everything can be configured in depth, for example whether SQL query text is collected.
