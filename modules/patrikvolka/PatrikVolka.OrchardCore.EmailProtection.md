---
title: Email Protection
slug: PatrikVolka.OrchardCore.EmailProtection
description:
  Protects email addresses on Orchard Core websites from spam bots. Addresses are obfuscated in the page, or revealed
  only after the visitor clicks, with a rate limit per IP address. Includes automatic detection and Razor helpers.
projectUrl: https://github.com/patrikvolka/PV.EmailProtectionModule
documentationUrl: https://github.com/patrikvolka/PV.EmailProtectionModule#readme
nuGetPackageId: PatrikVolka.OrchardCore.EmailProtection
tags:
  - email
  - anti-spam
  - obfuscation
  - security
author:
  name: Patrik Volka
  url: https://patrik-volka.cz
  imageUrl: https://avatars.githubusercontent.com/u/2351813
licenses: [MIT]
dependencies: ["OrchardCore.Contents", "OrchardCore.Settings", "OrchardCore.Resources"]
versions:
  - 3.0.1
pubDatetime: 2026-12-25T10:41:27Z
features:
  - id: PV.EmailProtectionModule
    name: Email Protection
    description: "Protects email addresses published on the website from being harvested by spam bots. Addresses are detected automatically when the page is rendered and either obfuscated and restored by JavaScript, or revealed by the server only after the visitor clicks, with a rate limit per IP address."
    category: Security
    dependencies:
      - OrchardCore.Contents
      - OrchardCore.Settings
      - OrchardCore.Resources
---

Protects email addresses published on your website from being harvested by spam bots. The stored content does not change; addresses are protected when the page is rendered.

There are two protection modes:

- **Obfuscation:** the address is encoded in the page and JavaScript turns it into a `mailto:` link. The visitor does not have to do anything.
- **Reveal on click:** the page contains only an encrypted token. The server returns the address after the visitor clicks, with a rate limit per IP address.

The module detects addresses in page content, links, attributes, the page title and meta tags. It can also remove them from structured data (JSON-LD), and it provides Razor helpers for templates.

No website-side protection is unbreakable. See [what each mode stops](https://github.com/patrikvolka/PV.EmailProtectionModule#protection-level).

The theme layout must render the `Stylesheet` and `FootScript` resources.

See the [module page](https://patrik-volka.cz/en/portfolio/email-protection-module), the [administrator guide](https://github.com/patrikvolka/PV.EmailProtectionModule/blob/main/GUIDE.md) and the [developer documentation](https://github.com/patrikvolka/PV.EmailProtectionModule#readme).
