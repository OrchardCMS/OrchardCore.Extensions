---
title: Google Consent Mode v2
slug: PatrikVolka.OrchardCore.GoogleConsent2
description:
  Cookie consent banner and Google Consent Mode v2 for Orchard Core. Runs Google Analytics, Google Ads, Tag Manager,
  Meta Pixel, Microsoft Clarity and other scripts only after the visitor consents, and keeps consent records.
projectUrl: https://github.com/patrikvolka/PV.GoogleConsent2Module
documentationUrl: https://github.com/patrikvolka/PV.GoogleConsent2Module#readme
nuGetPackageId: PatrikVolka.OrchardCore.GoogleConsent2
tags:
  - cookies
  - privacy
  - consent mode
  - gdpr
  - analytics
author:
  name: Patrik Volka
  url: https://patrik-volka.cz
  imageUrl: https://avatars.githubusercontent.com/u/2351813
licenses: [MIT]
dependencies: ["OrchardCore.Settings", "OrchardCore.Resources"]
versions:
  - 3.0.1
pubDatetime: 2026-12-25T09:44:00Z
features:
  - id: PV.GoogleConsent2Module
    name: Google Consent Mode v2
    description: "Adds a cookie consent banner and cookie settings to every front-end page and sets up Google Consent Mode v2. Google tags, Meta Pixel, Microsoft Clarity, Seznam Sklik and custom scripts run only after the visitor consents to their category. Consent records can be searched and exported to CSV."
    category: Analytics
    dependencies:
      - OrchardCore.Settings
      - OrchardCore.Resources
---

Adds a consent banner and cookie settings to every front-end page and runs tracking scripts only after the visitor consents to their category. The banner is inserted automatically, without editing the theme layout.

- Google Consent Mode v2 for Google Analytics, Google Ads and Google Tag Manager
- Meta Pixel, Microsoft Clarity, Seznam Sklik and custom scripts controlled by consent
- Consent records with search and CSV export, stored without IP addresses
- Configurable consent validity: up to 12 months for consent, at least 6 months for rejection
- Cookie list for visitors, with suggestions based on the enabled services
- Banner texts for each language of the website

The theme layout must render the `HeadScript`, `Stylesheet` and `FootScript` resources and the Content zone.

See the [module page](https://patrik-volka.cz/en/portfolio/google-consent-mode-v2-module), the [administrator guide](https://github.com/patrikvolka/PV.GoogleConsent2Module/blob/main/GUIDE.md) and the [developer documentation](https://github.com/patrikvolka/PV.GoogleConsent2Module#readme).
