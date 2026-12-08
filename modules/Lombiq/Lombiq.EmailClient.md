---
title: Lombiq Email Client
slug: Lombiq.EmailClient
description:
  An email client for Orchard Core that fetches emails, including attachments, from an IMAP server, and can sync them
  periodically from a background task, for example to create content items from emails.
projectUrl: https://github.com/Lombiq/Orchard-Email-Client
documentationUrl: https://github.com/Lombiq/Orchard-Email-Client
nuGetPackageId: Lombiq.EmailClient
tags:
  - Email
  - IMAP
author:
  name: Lombiq Technologies
  url: https://lombiq.com/
  imageUrl: https://avatars.githubusercontent.com/u/8158177
licenses: [BSD-3-Clause]
versions:
  - 3.x
pubDatetime: 2026-12-07T12:00:00Z
features:
  - id: Lombiq.EmailClient
    name: "Lombiq Email Client - Base"
    description: "Base functionality for the email client, such as content types and shared services. It is enabled by dependency only: turn on a specific email provider feature, like IMAP, and this feature gets enabled together with it."
    category: Email
  - id: Lombiq.EmailClient.Imap
    name: "Lombiq Email Client - IMAP"
    description: "IMAP email provider for the email client. Configure the server under Configuration > Settings > IMAP or in appsettings.json, then use the `IEmailClient` service to fetch emails and process their attachments, optionally filtered, for example by subject."
    category: Email
    dependencies:
      - Lombiq.EmailClient
  - id: Lombiq.EmailClient.EmailSync
    name: "Lombiq Email Client - Email Sync"
    description: "Syncs emails from an email provider periodically from a background task. Configure it under Configuration > Settings > Email Sync, and hook into the process in an extensible way, for example to create content items from incoming emails."
    category: Email
    dependencies:
      - Lombiq.EmailClient
---
An email client for Orchard Core that can fetch emails (including attachments) from a server. Right now it supports IMAP only. There's also a feature that syncs emails periodically from a background task in an extensible way, so you can, for example, create content items from emails.

For documented examples, check out the [samples project](https://github.com/Lombiq/Orchard-Email-Client/tree/dev/Lombiq.EmailClient.Samples).

## Features

- **Lombiq Email Client - Base** (`Lombiq.EmailClient`)
- **Lombiq Email Client - IMAP** (`Lombiq.EmailClient.Imap`)
- **Lombiq Email Client - Email Sync** (`Lombiq.EmailClient.EmailSync`)
