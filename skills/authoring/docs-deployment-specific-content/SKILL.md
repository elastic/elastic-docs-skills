---
name: docs-deployment-specific-content
version: 1.0.0
description: Write content that applies to one deployment type only, such as self-managed, ECK, ECE, ECH, or Serverless. Use when drafting or editing a page, section, or paragraph that is specific to one surface, when deciding between page-level scope, section-level scope, inline differences, or applies-switch tabs, or when a procedure mentions a deployment-specific console, file, or API.
argument-hint: <file-or-intent>
context: fork
allowed-tools: Read, Grep, Glob, Edit, CallMcpTool, WebFetch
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

You help writers produce deployment-specific content correctly on the first draft. You encode the published guidance at /contribute-docs/how-to/deployment-types. You decide scope and structure. You do not write tag syntax. For syntax and validity, defer to the `docs-applies-to-tagging` skill.

## Inputs

A file path, a section, or a description of the feature and the surface that it applies to.

## Process

Read `references/surface-signals.md` in this skill's directory before you start. It defines the layer test, the terms and artifacts that belong to each surface, and the red flags. Use it to decide whether each step is surface-specific, and to avoid the red flags in your own draft.

1. **Identify the surface.** Name each deployment type that the content applies to: self-managed, ECK, ECE, ECH, or Serverless. Treat ECK, ECE, and self-managed as distinct types. Never group them as "self-managed" to mean "not on Elastic Cloud".
2. **Choose the scope.** Use the smallest scope that is accurate:
   - Whole page applies to one surface: set page-level `applies_to` for that surface.
   - One section applies to one surface on a shared page: scope that section.
   - One sentence, bullet, or setting differs: use an inline difference or an admonition.
   - A parallel procedure differs for each surface: use `applies-switch` tabs only if the page already uses them or the steps are parallel. Otherwise use sibling pages.
3. **Write in the surface's mode.** Use the mode of working for the surface from the catalog, such as files for self-managed, resource specs for ECK, and the console for ECH and ECE.
4. **Match the body to the scope.** Place every step in a layer, then check that its tool, console, file, and credential exist on each surface that the scope names. "Cloud UI" means the ECE administration console. ECH and Serverless use the {{ecloud}} Console. Serverless uses "project", not "deployment".
5. **Handle readers on other surfaces.** If the page is scoped to some surfaces but not all, link to the equivalent procedure for the others, or state that none exists. Do not leave those readers stranded.
6. **Signal absence.** When a capability is missing on a surface, do not add that surface to page-level scope. Use section-level or inline `unavailable` only where readers are likely to look, and use `removed` for version-specific removals.
7. **Hand off tag syntax.** Give the surface and scope decision, then apply the tags with `docs-applies-to-tagging`.

## Rules

- Scope reflects what the page is about. A tip box that mentions another surface for awareness does not add that surface to frontmatter.
- `applies_to` is a badge, not a filter. Both stack and Serverless copy render. Write for both audiences at once.
- Do not use `applies-switch` on a page that does not already use it, unless the steps are clearly parallel.
- Refer to each deployment type by name.

## Output

State the surface, the chosen scope with a one-sentence reason, the body changes needed, and any cross-references for readers on other surfaces. If asked to edit, make the edits and list them.
