---
title: PV AI Core
slug: PatrikVolka.OrchardCore.AI.Core
description:
  Shared AI access for Orchard Core modules. Administrators manage connections to OpenAI-compatible APIs (including
  local LLMs), Anthropic and Google and choose the enabled models; modules call them through Microsoft.Extensions.AI,
  including batch processing.
projectUrl: https://github.com/patrikvolka/PV.OrchardCore.AI.Core
documentationUrl: https://github.com/patrikvolka/PV.OrchardCore.AI.Core#readme
nuGetPackageId: PatrikVolka.OrchardCore.AI.Core
tags:
  - ai
  - llm
  - openai
  - anthropic
  - gemini
  - ollama
author:
  name: Patrik Volka
  url: https://patrik-volka.cz
  imageUrl: https://avatars.githubusercontent.com/u/2351813
licenses: [MIT]
dependencies: ["OrchardCore.Settings"]
versions:
  - 3.0.1
pubDatetime: 2026-12-31T08:27:36Z
features:
  - id: PV.OrchardCore.AI.Core
    name: AI Core
    description: "Manages connections to AI providers (OpenAI-compatible APIs including local LLMs, Anthropic and Google) and the catalog of enabled models offered to other modules. Modules call the models through the standard Microsoft.Extensions.AI interfaces. On its own, it adds no AI features to the website."
    category: Artificial Intelligence
    dependencies:
      - OrchardCore.Settings
---

Shared AI access for Orchard Core modules. Administrators set up connections and enable models in one place; modules call them through the standard `Microsoft.Extensions.AI` interfaces. On its own, the module adds no AI features to the website.

- OpenAI and compatible APIs (LiteLLM, Ollama, LM Studio, vLLM), Anthropic, Google Gemini
- Chat, embeddings and image generation
- Catalog of enabled models and an `<ai-model-picker>` tag helper for module settings
- Batch processing with results delivered in the background
- Keys encrypted separately for each tenant

Anthropic, batches in the OpenAI format and image generation are **experimental**: they have not yet been tested against the real APIs.

See the [administrator guide](https://github.com/patrikvolka/PV.OrchardCore.AI.Core/blob/main/GUIDE.md) and the [developer documentation](https://github.com/patrikvolka/PV.OrchardCore.AI.Core#readme).
