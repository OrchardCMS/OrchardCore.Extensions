---
title: Lombiq Audit Trail Extensions
slug: Lombiq.AuditTrailExtensions
description:
  Adds extra functionality on top of the Orchard Core Audit Trail module, such as a service for working with previous versions of content items using the Content Saved events recorded by Audit Trail.
projectUrl: https://github.com/Lombiq/Audit-Trail-Extensions
documentationUrl: https://github.com/Lombiq/Audit-Trail-Extensions
nuGetPackageId: Lombiq.AuditTrailExtensions
tags:
  - Audit Trail
  - Versioning
  - Content
author:
  name: Lombiq Technologies
  url: https://lombiq.com/
  imageUrl: https://avatars.githubusercontent.com/u/8158177
licenses: [BSD-3-Clause]
dependencies: ["OrchardCore.Contents", "OrchardCore.AuditTrail"]
versions:
  - 1.x
  - 2.x
  - 3.x
pubDatetime: 2026-12-07T12:00:00Z
features:
  - id: Lombiq.AuditTrailExtensions
    name: "Lombiq Audit Trail Extensions"
    description: "Extends the stock Audit Trail module. It currently provides `IAuditTrailContentVersionNumberService`, a service for working with previous versions of content items using the Content Saved events that Audit Trail records, even for content types that are not `Versionable`."
    category: Content
    dependencies:
      - OrchardCore.Contents
      - OrchardCore.AuditTrail
---
A module with additional features for the [Audit Trail module](https://docs.orchardcore.net/en/latest/reference/modules/AuditTrail/) in Orchard Core.

It currently includes `IAuditTrailContentVersionNumberService`, a service for working with previous versions of content items (even if they aren't `Versionable`) using the Content Saved events stored by Audit Trail.
