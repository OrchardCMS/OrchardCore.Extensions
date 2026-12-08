---
title: Lombiq Login as Anybody
slug: Lombiq.LoginAsAnybody
description:
  Lets administrator users log in as any registered user, so they can see how the site behaves for that user.
projectUrl: https://github.com/Lombiq/Orchard-Login-as-Anybody
documentationUrl: https://github.com/Lombiq/Orchard-Login-as-Anybody
nuGetPackageId: Lombiq.LoginAsAnybody
tags:
  - Security
  - Users
  - Impersonation
author:
  name: Lombiq Technologies
  url: https://lombiq.com/
  imageUrl: https://avatars.githubusercontent.com/u/8158177
licenses: [BSD-3-Clause]
dependencies: ["OrchardCore.Users"]
versions:
  - 1.x
  - 2.x
  - 3.x
pubDatetime: 2026-12-07T12:00:00Z
features:
  - id: Lombiq.LoginAsAnybody
    name: "Lombiq Login as Anybody"
    description: "Adds a button to the Security > Users page that logs you in as the selected registered user, which is useful to see how your Orchard Core app behaves for certain users. Only administrators with the `LoginAsAnybody` permission can use it."
    category: Security
    dependencies:
      - OrchardCore.Users
---
Orchard Core module for administrators to be able to log in as any user. You can watch a demo video of it [here](https://www.youtube.com/watch?v=UlZhblts1BI).

The feature is only available to administrator users with the `LoginAsAnybody` permission, so it's not a way to get around security.
