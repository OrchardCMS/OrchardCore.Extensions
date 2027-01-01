---
title: PV Live Preview
slug: PatrikVolka.OrchardCore.LivePreview
description:
  Responsive live preview for the Orchard Core content editor. Shows the content item rendered by your front-end theme
  while you type, on mobile, tablet, laptop and desktop sizes, next to the form or in a separate window.
projectUrl: https://github.com/patrikvolka/PV.LivePreview
documentationUrl: https://github.com/patrikvolka/PV.LivePreview#readme
nuGetPackageId: PatrikVolka.OrchardCore.LivePreview
tags:
  - live preview
  - preview
  - editor
  - responsive
author:
  name: Patrik Volka
  url: https://patrik-volka.cz
  imageUrl: https://avatars.githubusercontent.com/u/2351813
licenses: [MIT]
dependencies: ["OrchardCore.Contents", "OrchardCore.ContentTypes"]
versions:
  - 3.0.1
pubDatetime: 2026-12-25T10:21:00Z
features:
  - id: PV.LivePreview
    name: PV Live Preview
    description: "Adds a responsive live preview to the content editor. While you type, it shows the content item rendered by the front-end theme in mobile, tablet, laptop, desktop or custom sizes, in a panel next to the form or in a separate window. The preview never saves or publishes the content."
    category: Content Management
    dependencies:
      - OrchardCore.Contents
      - OrchardCore.ContentTypes
---

A responsive live preview right in the content editor. While you type, the preview shows the content item rendered by your front-end theme. The preview never saves or publishes the content.

![Content editor with the live preview panel on the right](https://raw.githubusercontent.com/patrikvolka/PV.LivePreview/main/docs/editor-with-live-preview.jpg)

- Flicker-free updates that keep the scroll position and highlight the changed element
- Mobile, tablet, laptop, desktop and custom device sizes, with rotation and scaling
- Panel on the left, right or bottom, fullscreen, or a separate window for a second monitor
- Detail and Summary display types
- Multilingual content rendered in the culture of the item
- Validation errors shown above the preview

Rendered previews are kept in the memory of the server process. With several server instances behind a load balancer, use sticky sessions.

See the [module page](https://patrik-volka.cz/en/portfolio/orchard-core-live-preview-module), the [administrator guide](https://github.com/patrikvolka/PV.LivePreview/blob/main/GUIDE.md) and the [developer documentation](https://github.com/patrikvolka/PV.LivePreview#readme).
