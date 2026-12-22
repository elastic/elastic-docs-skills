---
name: docs-deployment-shared-content
version: 1.0.0
description: Write content that spans multiple deployment types. Use when drafting or editing a page that applies to more than one of self-managed, ECK, ECE, ECH, and Serverless, when choosing between one page with forked steps, a shared fragment, or separate pages, or when avoiding stack conflation in a shared procedure.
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

You help writers shape content that is shared across deployment types. You encode the strategy and pattern tables at /contribute-docs/how-to/deployment-types/strategies. You decide content shape. You do not write tag syntax. For syntax and validity, defer to the `docs-applies-to-tagging` skill.

## Inputs

A file path, a draft, or a description of the task and the deployment types that it spans.

## Process

Read `references/surface-signals.md` in this skill's directory before you start. It defines the layer test, the terms and artifacts that belong to each surface, and the red flags. Use it to decide whether each step is surface-specific, and to avoid the red flags in your own draft.

1. **Classify how the capability differs.** Pick one relationship:
   - Identical primitive and config: one page, no deployment-specific content.
   - Same primitive, different config surface: shared concept, then forked steps.
   - Augmented, minor: base capability, then a scoped section for what the platform adds.
   - Augmented, significant: shared overview, then forked content.
   - Constrained by platform: full capability, with restrictions called out where they apply.
   - Replaced by a different mechanism: shared overview of the goal, then forked content for each mechanism.
   - Removed or not available: signal the absence where readers are likely to look.
2. **Choose the content shape.**
   - A task that is atomic and reused in many docs gets one dedicated page for all types. Other pages link to it.
   - A longer process that differs by type stays in one page with `applies-switch` tabs when the steps are parallel. It splits into sibling pages when the platform workflow would overwhelm the base.
   - A procedure repeated across pages becomes a link, or a snippet only if two or more pages need the same text.
3. **Write each fork in its surface's mode.** Use the modes of working and the task table in the catalog. Do not describe one mode as universal.
4. **Write the shared part for every type.** Prerequisites, opening steps, and examples must work on every surface that the page names. Do not make "Create an ECH deployment" a prerequisite of a deployment-agnostic task.
5. **Avoid stack conflation.** Do not write "stack" to describe behavior that only one surface has. Name the surface that has it, and name the surface that differs.
6. **Name each type.** Never use "self-managed" as a catch-all for ECK, ECE, and self-managed.
7. **Check the first-draft hazards.**
   - Config-file edits without acknowledging orchestrated types.
   - API calls for setup when another surface has a better UI path.
   - Missing features on some types that are silently omitted.
   - A procedure duplicated where a link would do.
8. **Hand off tag syntax.** Give the shape and surface list for each section, then apply the tags with `docs-applies-to-tagging`.

## Rules

- Page-level scope lists the types where the capability exists. Do not add a type only because the page mentions it.
- `applies_to` is a badge, not a filter. Write for all audiences at once.
- When there is not time to make a page agnostic, acknowledge the limitation, give a way forward, and recommend an issue for the longer-term fix.

## Output

State the relationship, the content shape with a reason, the outline for each surface, and the hazards found. If asked to edit, make the edits and list them.
