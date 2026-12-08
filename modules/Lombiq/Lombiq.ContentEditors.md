---
title: Lombiq Content Editors
slug: Lombiq.ContentEditors
description:
  Module for managing advanced content editing processes based on editor groups and asynchronous operations, with
  multi-page editors that load and save data independently.
projectUrl: https://github.com/Lombiq/Orchard-Content-Editors
documentationUrl: https://github.com/Lombiq/Orchard-Content-Editors
nuGetPackageId: Lombiq.ContentEditors
tags:
  - Content editor
  - Async editor
  - Vue.js
author:
  name: Lombiq Technologies
  url: https://lombiq.com/
  imageUrl: https://avatars.githubusercontent.com/u/8158177
licenses: [BSD-3-Clause]
dependencies: ["Lombiq.VueJs.Resources", "OrchardCore.ContentFields"]
versions:
  - 1.x
  - 2.x
  - 3.x
pubDatetime: 2026-12-07T12:00:00Z
features:
  - id: Lombiq.ContentEditors.AsyncEditor
    name: "Lombiq Async Editor"
    description: "Provides the infrastructure for building content editors that load and save content asynchronously, based on editor groups. An editor can optionally render multiple pages, and each page loads and saves its own data independently, which suits long, multi-step editing processes."
    category: Content
    dependencies:
      - Lombiq.VueJs.Resources
      - OrchardCore.ContentFields
---
Module for managing advanced content editing processes based on editor groups and asynchronous operations. Watch a demo video of it from the Orchard Community Meeting [here](https://www.youtube.com/watch?v=WJ4dmbG9oVs).
