---
title: Lombiq Privacy
slug: Lombiq.Privacy
description:
  "Data protection and privacy features related to the GDPR: a privacy consent banner, and consent checkboxes for
  registration, external registration and forms."
projectUrl: https://github.com/Lombiq/Orchard-Privacy
documentationUrl: https://github.com/Lombiq/Orchard-Privacy
nuGetPackageId: Lombiq.Privacy
tags:
  - Privacy
  - GDPR
  - Consent
author:
  name: Lombiq Technologies
  url: https://lombiq.com/
  imageUrl: https://avatars.githubusercontent.com/u/8158177
licenses: [BSD-3-Clause]
dependencies: ["OrchardCore.CustomSettings", "OrchardCore.Users.Registration", "OrchardCore.Users.ExternalAuthentication", "OrchardCore.Forms"]
versions:
  - 1.x
  - 2.x
  - 3.x
pubDatetime: 2026-12-07T12:00:00Z
features:
  - id: Lombiq.Privacy
    name: "Lombiq Privacy"
    description: "The base feature of the module with various data protection and privacy-related, GDPR-ready services. The consent features depend on it, so it is enabled together with them. Remember to create a privacy policy page to link to from the consent features."
    category: Privacy
  - id: Lombiq.Privacy.ConsentBanner
    name: "Lombiq Privacy - Consent banner"
    description: "Shows a banner where users can accept the privacy policy. Anonymous users can accept or reject it, and the decision is stored in a cookie. Authenticated users can accept it, which covers users who registered before a consent feature was in place."
    category: Privacy
    dependencies:
      - Lombiq.Privacy
      - OrchardCore.CustomSettings
  - id: Lombiq.Privacy.RegistrationConsent
    name: "Lombiq Privacy - Registration consent"
    description: "Adds a privacy consent checkbox to the registration form that users need to check to be able to register. After registration, the consent is stored in the PrivacyConsent section of the user's properties, so you have a record of it."
    category: Privacy
    dependencies:
      - Lombiq.Privacy
      - OrchardCore.CustomSettings
      - OrchardCore.Users.Registration
  - id: Lombiq.Privacy.ExternalRegistrationConsent
    name: "Lombiq Privacy - External Registration consent"
    description: "Adds a privacy consent checkbox to the external registration form, used when users register with an external login provider. Users need to check it to register, and their consent is stored in the PrivacyConsent section of the user's properties."
    category: Privacy
    dependencies:
      - Lombiq.Privacy
      - Lombiq.Privacy.RegistrationConsent
      - OrchardCore.Users.ExternalAuthentication
  - id: Lombiq.Privacy.FormConsent
    name: "Lombiq Privacy - Form consent"
    description: "Provides the Privacy Consent Checkbox widget that can be added to any form built with the Forms module, so users must accept the privacy policy before posting. Validate the consent with the Validate Privacy Consent Checkbox workflow activity."
    category: Privacy
    dependencies:
      - Lombiq.Privacy
      - OrchardCore.CustomSettings
      - OrchardCore.Forms
---
Orchard Core module containing features related to data protection and privacy, and the EU law on it, the [General Data Protection Regulation](https://eur-lex.europa.eu/legal-content/EN/TXT/?qid=1462439808430&uri=CELEX:32016R0679) (GDPR). Check out a demo video of it [here](https://www.youtube.com/watch?v=GnyYL9Zdo8Q).

**Important!** Using this module will not make your site GDPR-compliant alone. Don't forget to create a privacy policy page that you link to from the consent features.

## Features

- **Lombiq Privacy** (`Lombiq.Privacy`)
- **Lombiq Privacy - Consent banner** (`Lombiq.Privacy.ConsentBanner`)
- **Lombiq Privacy - Registration consent** (`Lombiq.Privacy.RegistrationConsent`)
- **Lombiq Privacy - External Registration consent** (`Lombiq.Privacy.ExternalRegistrationConsent`)
- **Lombiq Privacy - Form consent** (`Lombiq.Privacy.FormConsent`)
