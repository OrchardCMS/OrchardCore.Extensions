---
title: Lombiq Marketing - URL Shortener
slug: Lombiq.Marketing.UrlShortener
description:
  Adds a Short URL content type for creating short URLs that redirect to long URLs, with optional UTM values and
  extension points for tracking redirects.
projectUrl: https://github.com/Lombiq/Orchard-Marketing
documentationUrl: https://github.com/Lombiq/Orchard-Marketing/blob/dev/Lombiq.Marketing.UrlShortener/Readme.md
nuGetPackageId: Lombiq.Marketing.UrlShortener
tags:
  - Marketing
  - URL shortener
  - Redirects
author:
  name: Lombiq Technologies
  url: https://lombiq.com/
  imageUrl: https://avatars.githubusercontent.com/u/8158177
licenses: [BSD-3-Clause]
dependencies: ["Lombiq.Marketing", "OrchardCore.ContentFields"]
versions:
  - 3.x
pubDatetime: 2026-12-07T12:00:00Z
features:
  - id: Lombiq.Marketing.UrlShortener
    name: "Lombiq Marketing - URL Shortener"
    description: "Adds a Short URL content type, managed under Tools > Short URLs, for short redirects to destination URLs. Each entry can store UTM values, which are passed to `IShortUrlRedirectEventHandler` implementations so other modules can register hits when a redirect happens."
    category: Marketing
    dependencies:
      - Lombiq.Marketing
      - OrchardCore.ContentFields
---
This module adds short URL support to Orchard Core. The redirect goes to the configured destination URL as-is: the UTM values are not added to the browser redirect, but are passed to the registered redirect event handlers, for example for analytics hit registration.
