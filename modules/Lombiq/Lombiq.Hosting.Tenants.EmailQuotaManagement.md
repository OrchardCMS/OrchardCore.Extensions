---
title: Lombiq Tenants Email Quota Management
slug: Lombiq.Hosting.Tenants.EmailQuotaManagement
description:
  Limits how many emails each tenant can send per month when it uses the default email provider configured for the
  whole app, and warns administrators when the quota is reached.
projectUrl: https://github.com/Lombiq/Hosting-Tenants
documentationUrl: https://github.com/Lombiq/Hosting-Tenants/blob/dev/Lombiq.Hosting.Tenants.EmailQuotaManagement/Readme.md
nuGetPackageId: Lombiq.Hosting.Tenants.EmailQuotaManagement
tags:
  - Multi-tenancy
  - SaaS
  - Email
  - Quota
author:
  name: Lombiq Technologies
  url: https://lombiq.com/
  imageUrl: https://avatars.githubusercontent.com/u/8158177
licenses: [BSD-3-Clause]
dependencies: ["Lombiq.HelpfulExtensions.Emails"]
versions:
  - 1.x
  - 2.x
  - 3.x
pubDatetime: 2026-12-07T12:00:00Z
features:
  - id: Lombiq.Hosting.Tenants.EmailQuotaManagement
    name: "Lombiq Hosting - Tenants Email Quota Management"
    description: "Sets a monthly email quota per tenant (1000 by default, configurable globally or per tenant) for tenants that use the email host predefined in the app configuration. When the quota is reached, emails are not sent, Administrators get notified and a warning appears on the dashboard."
    category: Hosting
    dependencies:
      - Lombiq.HelpfulExtensions.Emails
---
With the help of this module, you can restrict the maximum number of emails sent per tenant per month, if the tenants use one of the default email providers configured using environment variables or the _appsettings.json_ file.

The email settings page always shows the current quota status when the tenant uses the predefined host.
