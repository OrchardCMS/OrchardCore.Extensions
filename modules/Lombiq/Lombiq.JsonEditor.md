---
title: Lombiq JSON Editor
slug: Lombiq.JsonEditor
description:
  Displays a JSON editor like the one on jsoneditoronline.org, as a content field, a tag helper, or an editor for
  whole content items.
projectUrl: https://github.com/Lombiq/Orchard-JSON-Editor
documentationUrl: https://github.com/Lombiq/Orchard-JSON-Editor
nuGetPackageId: Lombiq.JsonEditor
tags:
  - JSON
  - Editor
  - Content
author:
  name: Lombiq Technologies
  url: https://lombiq.com/
  imageUrl: https://avatars.githubusercontent.com/u/8158177
licenses: [BSD-3-Clause]
dependencies: ["OrchardCore.Contents", "OrchardCore.ResourceManagement"]
versions:
  - 1.x
  - 2.x
  - 3.x
pubDatetime: 2026-12-07T12:00:00Z
features:
  - id: Lombiq.JsonEditor
    name: "Lombiq JSON Editor"
    description: "Displays a JSON editor like the one on jsoneditoronline.org. Use it as a content field by adding a JSON Field to a content type, or from your own views with the `<json-editor>` tag helper, which takes an object or an already serialized JSON string."
    category: Content
    dependencies:
      - OrchardCore.Contents
      - OrchardCore.ResourceManagement
  - id: Lombiq.JsonEditor.ContentEditor
    name: "Lombiq JSON Content Editor"
    description: "Adds an actions menu item to the content item list for editing content items as JSON. It helps inspect how a content item is stored in the YesSql database without querying it or exporting it, and lets you edit properties that have no editor."
    category: Content
    dependencies:
      - Lombiq.JsonEditor
---
Orchard Core module for displaying a JSON editor like on [jsoneditoronline.org](https://jsoneditoronline.org/). Watch a demo video of it from the Orchard Community Meeting [here](https://www.youtube.com/watch?app=desktop&v=nFhRjhXTKAY).

## Features

- **Lombiq JSON Editor** (`Lombiq.JsonEditor`)
- **Lombiq JSON Content Editor** (`Lombiq.JsonEditor.ContentEditor`)
