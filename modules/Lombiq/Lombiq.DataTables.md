---
title: Lombiq Data Tables
slug: Lombiq.DataTables
description:
  An Orchard Core wrapper around the DataTables library for displaying sortable, searchable and paginated tabular data
  from custom data sources.
projectUrl: https://github.com/Lombiq/Orchard-Data-Tables
documentationUrl: https://github.com/Lombiq/Orchard-Data-Tables
nuGetPackageId: Lombiq.DataTables
tags:
  - DataTables
  - Tables
  - Vue.js
author:
  name: Lombiq Technologies
  url: https://lombiq.com/
  imageUrl: https://avatars.githubusercontent.com/u/8158177
licenses: [BSD-3-Clause]
dependencies: ["OrchardCore.Contents", "OrchardCore.ResourceManagement", "OrchardCore.Queries"]
versions:
  - 1.x
  - 2.x
  - 3.x
pubDatetime: 2026-12-07T12:00:00Z
features:
  - id: Lombiq.DataTables
    name: "Lombiq Data Tables"
    description: "Displays data with jQuery DataTables. Use the `<datatable>` tag helper for static content, or the `Lombiq_DataTable` shape with a custom data provider for sortable, searchable, paginated data, including index-based providers for expensive queries. Also ships a Vue.js component with the same look."
    category: Content
    dependencies:
      - OrchardCore.Contents
      - OrchardCore.ResourceManagement
      - OrchardCore.Queries
---
An Orchard Core wrapper around the [DataTables](https://datatables.net/) library for displaying tabular data from custom data sources.

For asynchronous data, write a provider by extending `DataTableDataProviderBase` or one of the provided base classes, then register it. If you only need an admin page with a single table, link to `/Admin/DataTable/{providerName}/{queryId?}` without writing a view. The repository includes a [sample module with a commented walkthrough](https://github.com/Lombiq/Orchard-Data-Tables/blob/dev/Lombiq.DataTables.Samples/Readme.md).
