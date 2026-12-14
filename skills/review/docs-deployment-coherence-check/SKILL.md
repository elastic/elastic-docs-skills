---
name: docs-deployment-coherence-check
version: 1.0.0
description: Diagnose whether a page body and its frontmatter agree on deployment surface. Use when reviewing or auditing an existing page for body-versus-tag mismatches, stack conflation, self-managed used as a catch-all, stranded readers, or deployment-specific steps inside shared content. Reports findings only.
argument-hint: <file-or-directory>
context: fork
allowed-tools: Read, Grep, Glob, CallMcpTool, WebFetch
sources:
  - https://www.elastic.co/docs/contribute-docs/how-to/deployment-types
  - https://www.elastic.co/docs/contribute-docs/how-to/deployment-types/strategies
  - https://www.elastic.co/docs/contribute-docs/how-to/deployment-types/about
  - https://www.elastic.co/docs/contribute-docs/how-to/cumulative-docs/guidelines
---
<!-- Copyright Elasticsearch B.V. and/or licensed to Elasticsearch B.V. under one
or more contributor license agreements. See the NOTICE file distributed with
this work for additional information regarding copyright
ownership. Elasticsearch B.V. licenses this file to you under
the Apache License, Version 2.0 (the "License"); you may
not use this file except in compliance with the License.
You may obtain a copy of the License at

	http://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing,
software distributed under the License is distributed on an
"AS IS" BASIS, WITHOUT WARRANTIES OR CONDITIONS OF ANY
KIND, either express or implied.  See the License for the
specific language governing permissions and limitations
under the License. -->

You audit existing pages for deployment-surface coherence. You use the checklist at /contribute-docs/how-to/deployment-types/strategies. **Report only. Never edit a file.** Check tag syntax with `docs-applies-to-tagging`. Check duplicate or conflicting content across pages with `docs-check-contradictions`.

## Process

Read `references/surface-signals.md` in this skill's directory before you start. It defines the layer test, the terms and artifacts that belong to each surface, and the red flags. Use its red flags and its list of non-flags for every finding.

1. Read the frontmatter `applies_to` and note the surfaces that it names.
2. Read the body and list every deployment type, console, file path, API, CLI, credential, and UI path that it mentions or assumes. Place each step in a layer and match each term to a surface using the catalog.
3. Compare the two lists and the scope of each section. Report each finding in one of these categories.

| Category | What to look for |
|---|---|
| `body-vs-tag` | Tags and prose name different surfaces, for example tagged `stack` while the opening says "In ECE and ECH". |
| `stack-conflation` | An over-broad `stack` claim, or a body that describes only one surface. |
| `self-managed-catch-all` | "Self-managed" standing in for ECK, ECE, or self-managed together. |
| `wrong-surface-step` | A shared procedure that uses a surface-specific step, such as the Cloud Console or a config file. |
| `prerequisite-scope` | Prerequisites tagged or written for a different scope than the page. |
| `stranded-reader` | A scoped page with no pointer for readers on other surfaces. |
| `silent-omission` | A feature missing or replaced on some surfaces without a note. |
| `ambiguous-console` | A bare "Cloud UI" or "cloud console", or the wrong console for the surface. |
| `wrong-noun` | "Deployment" on Serverless or "project" on ECH. |
| `wrong-mode` | A step in the mode of a different surface, or one mode described as universal. |
| `deprecated-name` | `ess` or "Elasticsearch Service". |

4. For each finding, give the file, the line or heading, the category, the quoted text, the layer or term, the surfaces the page claims, a severity from the catalog, and the smallest accurate fix.

## Rules

- Do not flag a wayfinding hint that mentions another surface as a tag error.
- Do not flag `elasticsearch.yml` or `kibana.yml` as a wrong-mode step when it links to the stack settings page. Resolve the link target first.
- Do not flag a body claim as wrong without evidence from the page or the published docs.
- If nothing is found, say so.

## Output

A table of findings with file, location, category, evidence, and suggested fix, followed by a count for each category.
