---
title: Lombiq Helpful Extensions
slug: Lombiq.HelpfulExtensions
description:
  "A collection of independent Orchard Core extensions in their own features: content types and widgets, migration code
  generation, shape tracing, Liquid tags, shortcodes, email templates, icon libraries, Orchard 1 recipe migration and
  more."
projectUrl: https://github.com/Lombiq/Helpful-Extensions
documentationUrl: https://github.com/Lombiq/Helpful-Extensions
nuGetPackageId: Lombiq.HelpfulExtensions
tags:
  - Widgets
  - Code generation
  - Shape tracing
  - Liquid
  - Icons
author:
  name: Lombiq Technologies
  url: https://lombiq.com/
  imageUrl: https://avatars.githubusercontent.com/u/8158177
licenses: [BSD-3-Clause]
dependencies: ["OrchardCore.Resources", "OrchardCore.ContentManagement", "OrchardCore.Flows", "OrchardCore.Html", "OrchardCore.Liquid", "OrchardCore.Title", "OrchardCore.Autoroute", "OrchardCore.Email", "OrchardCore.Markdown", "OrchardCore.Contents", "OrchardCore.Users.ResetPassword", "OrchardCore.Workflows", "OrchardCore.ContentFields", "OrchardCore.DisplayManagement"]
versions:
  - 1.x
  - 2.x
  - 3.x
pubDatetime: 2026-12-07T12:00:00Z
features:
  - id: Lombiq.HelpfulExtensions.CodeGeneration
    name: "Lombiq Helpful Extensions - Code Generation Helpful Extensions"
    description: "Generates migration code from content type definitions. Build or edit a content type on the admin, then copy the generated code shown under the content type editor into a migration class, so the type can be created from code instead of by hand."
    category: Development
    dependencies:
      - OrchardCore.Resources
  - id: Lombiq.HelpfulExtensions.ContentSets
    name: "Lombiq Helpful Extensions - Content Sets"
    description: "Adds an attachable, named content part that ties a content item to a set of variants of it. It works like the Content Localization part but is not tied to cultures: you generate the valid options from code or from a workflow, and switch between them from the admin."
    category: Development
    dependencies:
      - OrchardCore.ContentManagement
  - id: Lombiq.HelpfulExtensions.Flows
    name: "Lombiq Helpful Extensions - Flows Helpful Extensions"
    description: "Adds additional styling capabilities to Flow Part by making it possible to add CSS classes to widgets in the Flow Part editor. Attach `AdditionalStylingPart` to the content type that uses `FlowPart` to turn it on for that type."
    category: Content
    dependencies:
      - OrchardCore.Flows
  - id: Lombiq.HelpfulExtensions.Widgets
    name: "Lombiq Helpful Extensions - Helpful Widgets"
    description: "Adds helpful widget content types: a Container widget that holds further widgets through Flow Part, plus HTML, Liquid and Menu widgets. Built-in Orchard Core recipes add similar widgets, and this feature makes them available when you use a custom setup recipe too."
    category: Content
    dependencies:
      - OrchardCore.Html
      - OrchardCore.Liquid
      - OrchardCore.Title
  - id: Lombiq.HelpfulExtensions.ContentTypes
    name: "Lombiq Helpful Extensions - Helpful Content Types"
    description: "Adds basic content types that the built-in Orchard Core recipes would add, so you also have them when using a custom setup recipe. It currently includes Page, a customizable page content type with Flow Part and Autoroute Part."
    category: Content
    dependencies:
      - OrchardCore.Autoroute
      - OrchardCore.Flows
      - OrchardCore.Title
  - id: Lombiq.HelpfulExtensions.Security
    name: "Lombiq Helpful Extensions - Security Helpful Extensions"
    description: "Adds a content type definition setting and an authorization handler for stricter security. With Strict Securable enabled on a type, users need the exact type-specific permission (for example View_Page), and the generic ViewContent permission is no longer enough."
    category: Security
  - id: Lombiq.HelpfulExtensions.ShapeTracing
    name: "Lombiq Helpful Extensions - Shape Tracing Helpful Extensions"
    description: "Adds a dump of metadata about every shape to the HTML output. Check the page source to see how a shape is displayed, which alternates it has and how you can override it, which makes theme development and debugging easier."
    category: Development
  - id: Lombiq.HelpfulExtensions.Shortcodes
    name: "Lombiq Helpful Extensions - Shortcode Extensions"
    description: "Adds new shortcodes that can be used in HTML and Markdown content, on top of the ones provided by the Orchard Core Shortcodes module. For example, the `[em]` shortcode adds emphasis to the text placed between its opening and closing tags."
    category: Content
  - id: Lombiq.HelpfulExtensions.Emails
    name: "Lombiq Helpful Extensions - Emails"
    description: "Adds shape-based email template rendering and helpful email sending services. Each template is a shape named `EmailTemplate__{EmailTemplateID}` that uses a shared email layout, which you can extend by overriding the layout injection shape, for example to add a common footer."
    category: Messaging
    dependencies:
      - OrchardCore.Email
  - id: Lombiq.HelpfulExtensions.TargetBlank
    name: "Lombiq Helpful Extensions - Target Blank"
    description: 'Turns all external links on the site into links that open in a new tab by giving them the `target="_blank"` attribute. Enable the feature and it applies to every external link, with no need to edit content or templates one by one.'
    category: Content
  - id: Lombiq.HelpfulExtensions.SiteTexts
    name: "Lombiq Helpful Extensions - Site Texts"
    description: "Adds a content type that lets users with admin dashboard access customize string and HTML resources on the site via Markdown. If OrchardCore.ContentLocalization is enabled, it also tries to retrieve the localized version of the text when one is available."
    category: Content
    dependencies:
      - OrchardCore.Markdown
  - id: Lombiq.HelpfulExtensions.OrchardRecipeMigration
    name: "Lombiq Helpful Extensions - Orchard 1 Recipe Migration"
    description: "Converts Orchard 1 export XML files into Orchard Core recipes with a content step, from Configuration > Import/Export > Orchard 1 Recipe Migration. It handles common parts like CommonPart and BodyPart and can be extended with your own content, export and user converters."
    category: Development
    dependencies:
      - OrchardCore.Contents
  - id: Lombiq.HelpfulExtensions.Workflows.ResetPasswordActivity
    name: "Lombiq Helpful Extensions - Reset password workflow activity"
    description: "Adds a workflow activity that generates a reset password token for a user selected with a JavaScript expression. It sets the token and the reset URL as the activity's result, and can optionally store them in the workflow properties under a key you choose."
    category: Security
    dependencies:
      - OrchardCore.Users.ResetPassword
      - OrchardCore.Workflows
  - id: Lombiq.HelpfulExtensions.Trumbowyg
    name: "Lombiq Helpful Extensions - Trumbowyg code snippet"
    description: "Adds an option for inserting code snippets in the Trumbowyg editor, using a slightly modified version of the Trumbowyg highlight plugin and Prism for syntax highlighting. Add the highlight button to your Trumbowyg editor options to use it."
    category: Content
  - id: Lombiq.HelpfulExtensions.TrumbowygBlogPosts
    name: "Lombiq Helpful Extensions - Trumbowyg code snippet - Blog Posts"
    description: "Adds the code snippet option to the Trumbowyg editor of Blog Post content items, so blog authors can insert highlighted code without changing editor options themselves. It builds on the Trumbowyg code snippet feature, which it enables as a dependency."
    category: Content
    dependencies:
      - Lombiq.HelpfulExtensions.Trumbowyg
  - id: Lombiq.HelpfulExtensions.GoogleTag
    name: "Lombiq Helpful Extensions - Google Tag"
    description: "Adds a shape for Google Analytics using Google Tag Manager, along with a `<google-tag>` Razor tag helper for cshtml files and a `google_tag` Liquid tag, so you can add the tracking code to a theme with a property ID and cookie domain."
    category: Content
  - id: Lombiq.HelpfulExtensions.Liquid
    name: "Lombiq Helpful Extensions - Liquid Tags"
    description: "Adds various Liquid tags and filters, such as an `ifnotempty` block, `assign_array` for creating array variables, the `is_not_empty` filter, and `shapes_build_display`, which works like the built-in `shape_build_display` filter but on arrays for bulk operations."
    category: Liquid
  - id: Lombiq.HelpfulExtensions.Lucide
    name: "Lombiq Helpful Extensions - Lucide"
    description: "Adds the Lucide icon library as a script resource that themes and modules can use to render icons, and a Lucide Icon Picker editor for Text Field. The picker works like the built-in Icon Picker but selects Lucide icon names instead of Font Awesome ones."
    category: Content
    dependencies:
      - OrchardCore.ContentFields
      - OrchardCore.Resources
  - id: Lombiq.HelpfulExtensions.SimpleIcons
    name: "Lombiq Helpful Extensions - Simple Icons"
    description: "Adds the Simple Icons brand icon library. The SVG icons are served directly by the module, and you can display them with the SimpleIcon shape from Liquid or the `<simple-icon>` Razor tag helper, with optional labels, size and CSS classes."
    category: Content
    dependencies:
      - OrchardCore.DisplayManagement
---
Orchard Core module containing handy extensions, such as useful content types and widgets. Each extension lives in its own feature, so you only enable what you need.

Each extension has its own documentation, linked from the [readme](https://github.com/Lombiq/Helpful-Extensions).

## Features

- **Lombiq Helpful Extensions - Code Generation Helpful Extensions** (`Lombiq.HelpfulExtensions.CodeGeneration`)
- **Lombiq Helpful Extensions - Content Sets** (`Lombiq.HelpfulExtensions.ContentSets`)
- **Lombiq Helpful Extensions - Flows Helpful Extensions** (`Lombiq.HelpfulExtensions.Flows`)
- **Lombiq Helpful Extensions - Helpful Widgets** (`Lombiq.HelpfulExtensions.Widgets`)
- **Lombiq Helpful Extensions - Helpful Content Types** (`Lombiq.HelpfulExtensions.ContentTypes`)
- **Lombiq Helpful Extensions - Security Helpful Extensions** (`Lombiq.HelpfulExtensions.Security`)
- **Lombiq Helpful Extensions - Shape Tracing Helpful Extensions** (`Lombiq.HelpfulExtensions.ShapeTracing`)
- **Lombiq Helpful Extensions - Shortcode Extensions** (`Lombiq.HelpfulExtensions.Shortcodes`)
- **Lombiq Helpful Extensions - Emails** (`Lombiq.HelpfulExtensions.Emails`)
- **Lombiq Helpful Extensions - Target Blank** (`Lombiq.HelpfulExtensions.TargetBlank`)
- **Lombiq Helpful Extensions - Site Texts** (`Lombiq.HelpfulExtensions.SiteTexts`)
- **Lombiq Helpful Extensions - Orchard 1 Recipe Migration** (`Lombiq.HelpfulExtensions.OrchardRecipeMigration`)
- **Lombiq Helpful Extensions - Reset password workflow activity** (`Lombiq.HelpfulExtensions.Workflows.ResetPasswordActivity`)
- **Lombiq Helpful Extensions - Trumbowyg code snippet** (`Lombiq.HelpfulExtensions.Trumbowyg`)
- **Lombiq Helpful Extensions - Trumbowyg code snippet - Blog Posts** (`Lombiq.HelpfulExtensions.TrumbowygBlogPosts`)
- **Lombiq Helpful Extensions - Google Tag** (`Lombiq.HelpfulExtensions.GoogleTag`)
- **Lombiq Helpful Extensions - Liquid Tags** (`Lombiq.HelpfulExtensions.Liquid`)
- **Lombiq Helpful Extensions - Lucide** (`Lombiq.HelpfulExtensions.Lucide`)
- **Lombiq Helpful Extensions - Simple Icons** (`Lombiq.HelpfulExtensions.SimpleIcons`)
