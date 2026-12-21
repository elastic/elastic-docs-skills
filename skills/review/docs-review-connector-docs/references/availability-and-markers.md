# Availability and API-only markers

Read this before writing any comment about where a connector or an action is available.

## Where a connector is available

Read `metadata.supportedFeatureIds` in the spec at the PR head. Each product lists only the connector types that carry its feature ID, through `listTypes({ featureId })`:

| Feature ID | Product | What readers get |
|---|---|---|
| `agentBuilder` | Agent Builder | Agent Builder lists the connector. Only actions with `isTool: true` become agent tools (`filterActionsBySelection` in `selected_actions.ts`). |
| `workflows` | Workflows | Workflows lists the connector and offers every action as a step. Workflows doesn't read `isTool`. |
| `contextEngine` | Context Engine | Context Engine can use the connector as a data source. |

A connector can declare any combination from its first release, and the order in the array means nothing. Don't infer availability from the PR title, from other connectors, or from an expected release order. Read the array every time.

An action with `isTool: false` defaults to the `destroy` scope (`resolveActionScope`), so these are usually the write and destructive actions. `isTool: false` keeps an action away from agents. It doesn't make the action "workflow-only": Workflows gets it only when the connector declares `workflows`. Otherwise, the action runs only through the Run a connector (`_execute`) API.

Then check the page against the combination:

- **Agent Builder and Workflows:** the page says "You can use this connector in **Agent Builder** and **Workflows**." No marker is required. `_(Not exposed to agents)_` is allowed on `isTool: false` actions.
- **Agent Builder only:** the page says **Agent Builder** only. Every `isTool: false` action carries `_(API only)_`, and nothing claims workflow use.
- **Workflows only:** the page says **Workflows** only. No action needs a marker, and nothing presents an action as an agent tool.

Report a page that claims more or less than the spec declares.

Context Engine isn't fully released, so connector pages don't mention it yet. Don't flag a page that leaves out Context Engine when the spec declares `contextEngine`.

`serverless` is unversioned. A bare `serverless: preview` promises availability as soon as the page publishes, so check it separately from the Stack version.

Serverless is a deployment type with its own availability, not an add-on to a Stack requirement. Don't suggest wording that puts it in a parenthesis, such as "or an Elastic serverless project". Serverless project types and tiers can gate capabilities, so check availability by project type and tier before you word or tag it.

## The marker policy

On an Agent Builder-only connector, recommend `_(API only)_` on every `isTool: false` action, explained once near the top. "Not yet available" doesn't tell readers what they can do with these actions today. They already work through the API.

Standard note, when the page has no explanation yet:

```markdown
This connector is currently available in **Agent Builder** only. Actions marked _(API only)_ aren't available to agents yet. You can run them with the [Run a connector](https://www.elastic.co/docs/api/doc/kibana/operation/operation-post-actions-connector-id-execute) API.
```

If the page already explains the marker in its own words, keep the author's wording and only swap the marker.

Then post one suggestion per marked action line, on the definition term:

```markdown
`deleteIndicator` _(API only)_
```

Also swap the marker in any other sentence that uses it. A summary table marker doesn't replace the marker on the action's own entry.

Other rules:

- Don't ask the author to add a forward-looking sentence such as "Workflow support is planned for a future release." If the page already has it, leave it. Specific, present-tense statements age better than promises.
- Don't flag a description, intro, or connector-list line because it lists an API-only action next to the others. These actions will be fully supported later.
- If the connector declares `workflows`, no marker is required. The contract test accepts only `_(Not exposed to agents)_`, and only on `isTool: false` actions. It fails on `_(API only)_` and `_(not yet available)_`. When the page already uses `_(Not exposed to agents)_` and explains it, keep the author's marker and wording.

## The contract test

`src/platform/packages/shared/kbn-connector-specs/src/connector_spec_quality_contract.test.ts` checks every connector page unless the spec sets `metadata.docsUrl`, to any value, including an empty string. When it applies:

- The page states exactly one availability, and it matches the spec: "You can use this connector in **Agent Builder** and **Workflows**.", `**Agent Builder** only`, or `**Workflows** only`.
- On a connector without `workflows`, every non-tool action carries `_(not yet available)_` or `_(API only)_` on its own line. Both markers pass.
- Only those actions may end with a marker.
- On a connector without `workflows`, workflow-use phrases are rejected. Internal vocabulary is rejected on every page.
- Links in the toc and snippet must point to existing pages.

The Kibana `create-connector` and `review-connector` skills still tell authors to use `_(not yet available)_`. Expect new PRs to arrive with it until those skills change.
