---
title: Lombiq Marketing - Pirsch analytics
slug: Lombiq.Marketing.Pirsch
description:
  Integrates the basics of Pirsch analytics into Orchard Core, with client-side tracking, an optional script proxy and
  server-side hit registration for short URL redirects.
projectUrl: https://github.com/Lombiq/Orchard-Marketing
documentationUrl: https://github.com/Lombiq/Orchard-Marketing/blob/dev/Lombiq.Marketing.Pirsch/Readme.md
nuGetPackageId: Lombiq.Marketing.Pirsch
tags:
  - Marketing
  - Analytics
  - Tracking
  - Pirsch
author:
  name: Lombiq Technologies
  url: https://lombiq.com/
  imageUrl: https://avatars.githubusercontent.com/u/8158177
licenses: [BSD-3-Clause]
dependencies: ["Lombiq.Marketing"]
versions:
  - 3.x
pubDatetime: 2026-12-07T12:00:00Z
features:
  - id: Lombiq.Marketing.Pirsch
    name: "Lombiq Marketing - Pirsch analytics"
    description: "Adds a basic Pirsch integration: client-side tracking with the script rendered into a selected zone (or manually with the ClientSideTracking shape), an optional proxy for the Pirsch script, Client Hints support, and server-side hit registration for short URL redirects."
    category: Marketing
    dependencies:
      - Lombiq.Marketing
---
This module integrates [Pirsch](https://pirsch.io/) analytics into Orchard Core. Together with the [URL Shortener](https://github.com/Lombiq/Orchard-Marketing/blob/dev/Lombiq.Marketing.UrlShortener/Readme.md) module, it also registers hits for short URL redirects on the server side.
