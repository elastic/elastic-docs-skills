# Connector page outline and recurring asks

## Target outline

Every connector page follows one outline, so a reader who knows one page finds the same sections in the same place on any other.

1. **Intro, first after the H1.** What the connector does and where it's available. If some capabilities start later, an untagged lead-in sentence, then tagged bullets.
2. **Prerequisites.** What the reader needs to have, on the vendor side and the Elastic side: licenses, roles, privileges, setup done elsewhere. Things to have, never steps.
3. **Create connectors in {{kib}}.** In this order, as H3s: vendor-side setup (for example **Get API credentials**), connector configuration, networking configuration, then **Test connectors**. Every instruction lives here.
4. **Actions reference.** Reference for every action, split into H3s when it helps (read, lookup, write). Name the H2 after the connector, for example "Oracle Database connector actions".
5. **Connector events**, only if the connector has them.
6. **How-tos.** Example-oriented tasks for one use case.

Tagging: the frontmatter carries the baseline lifecycle, so tag only what started later. Use one section tag for a group, not one per action. Put `serverless` first, then `stack`. When an existing page gains content that started in an earlier release, take the version from the minor that shipped it. Content new on `main` uses the version from SKILL.md step 2.

Ask for outline changes one comment at a time, anchored on the heading that moves. Don't rewrite whole sections in a suggestion.

## Recurring asks

Use these as starting points and adapt the anchor IDs to the page. Keep the page's existing anchor ID when you change a heading level, so links don't break.

**Create sentence with arrows.** Anchor on the line with `>`:

```suggestion
You can create connectors in **{{stack-manage-app}}** → **{{connectors-ui}}**.
```

**Menu paths in steps.** Same arrows, one bold element per menu item:

```suggestion
2. Go to **Administration** → **User Roles** and create or pick a role.
```

**Test connectors as the last H3 under Create:**

```suggestion
### Test connectors [<existing-anchor>]
```

Short reason: testing is the last step of creating the connector.

**Credentials and networking under Create.** No suggestion block, because the section moves. Ask on the heading:

> Should **Get API credentials** move up as the first H3 under **Create connectors in {{kib}}**? Readers need the credentials before they fill in the form, and that's the order we've been using on the other new connector pages.

**Required permissions after the steps that use them.** Requirements come first. When the page has a **Required permissions** section, ask whether it can come before the steps that send readers to it, for example as one of the first H3s under **Create connectors in {{kib}}**, before **Get API credentials**. No suggestion block, because the section moves. Keep the wording soft ("Would … fit better …?") and don't say other pages do it. The corpus is mixed: some pages put it after **Get API credentials**, and others put it in an H2 after the actions.

**Prerequisites mixed into the setup.** When the intro or the setup steps hold things readers need to have, such as a running vendor plugin, a supported edition, or network reachability, ask on the **Create connectors in {{kib}}** heading. Select this draft by default. No suggestion block, because the content moves:

> Would a short **Prerequisites** section before this one help? <the items> are things readers need to have before they start, rather than steps.

**No `## Overview` heading.** Fold its content into the intro, or into the section it repeats.

**Section name.** Keep a specific H2 title that names the connector, and skip an extra "summary table" heading for the table.

**Test notes in user docs.** Flag phrases such as "in testing", "has not been verified", or a "Notes from live use" heading. Ask for reader guidance instead: what the reader should expect or do. A heading like **Usage notes** works.

**Implementation details in user docs.** For each sentence that explains how the connector works, ask whether readers can act on it or would notice it. Flag retry counts and delays, internal page sizes and time budgets, how a request or signature is built, and notes on how the page was written, such as "the API reference doesn't name a permission, so the table lists…". Suggest the effect readers see instead: "The connector retries a rate-limited request automatically" or "The {{kib}} host clock must be correct". Keep the limits readers set or hit, such as `maxResults`, request timeouts, and size caps. Also keep how the connector authenticates, such as the auth method, where the credentials go, and how long a token lasts, because readers use these details to judge the security of the connection.

**Features that readers turn on in another product.** A connector page can gain a section for a feature that readers configure elsewhere, such as an Agent Builder tool option that changes what the connector sends. Readers who land on that section from a link can't tell why it's on the connector page. If the page doesn't already say how the feature uses the connector, suggest that the section opens with that relation, then the reader's problem, then where to turn the feature on.

**Duplicated content.** One explanation in one place. A trailing "Configure the connector" table that repeats the configuration fields should go, after any field it alone mentions moves up. The same applies across sections: a setup step that repeats a configuration field entry (for example, a certificate step next to the **CA certificate** field), or a Prerequisites bullet that lists as already done what a setup step does (for example, "an account exists" next to a step that adds the account). Keep the fact where the reader acts on it and drop the other copies.

**Connector list.** One entry per connector in the snippet, alphabetical within its group. Similar connectors share a group, for example **Endpoint security** for EDR and XDR products. When several open PRs add to the same list, say "whoever lands last could move it there" instead of asking for a change that depends on merge order.

**Links to sibling connector pages.** Only when the target page exists on `main`. Otherwise, ask that the PR merging second adds the link.

## Editorial basics

Review the prose as an editor, not only against the outline. Readers notice a sentence that is hard to follow, so flag that and suggest the fix. On a new page, every line is in scope. On an existing page, only the lines the PR changes are.

- **Semicolons that join clauses.** Split them into two sentences. Run `rg -n ';'` on the page, because they hide in table cells and parentheses.
- **Em dashes and "e.g."** Replace them with a colon, a new sentence, or "for example".
- **"Click".** Use "Select".
- **A sentence that packs several facts, conditions, or error cases.** Split it into sentences, or into two paragraphs when the second part is a separate case. Keep every fact.
- **Steps run together in one sentence.** Give each step its own sentence, for example with "First" and "Then".
- **US spelling.**

If you rewrite a line, lead with the reader's goal where it helps: "To keep waiting for the same file, call the action again…". When the line changes anyway, also capitalize the first word after a colon.

For a pattern that repeats across the page, such as joining semicolons or em dashes, add one general note to the review summary. Name the pattern, give the count, and say why it hurts readers. These patterns are common markers of AI-written text, so the note can say that. Then ask the developer to fix them across the page. Example:

> One general note: the page has 27 semicolons joining clauses. That's a common marker of AI-written text, and it makes the longer descriptions harder to follow. Could you split them into separate sentences? The same goes for em dashes and similar patterns on future connector pages. I've only left inline suggestions where a description needs breaking down.

Keep inline suggestions for lines where the fix needs a real rewrite, such as a long description that packs several facts or error cases. A one-word fix that the general note already covers doesn't get its own comment.

Don't flag passive voice in action descriptions, missing contractions, Oxford commas, correct and clear word choices, or sentence length on its own. These are nitpicks, and they bury the fixes readers notice.

## Don't flag

- A description, intro, or list line that mentions API-only actions. See `availability-and-markers.md`.
- Unchanged copy around the diff, unless a cross-reference in it is broken.
- A generic versus specific H2 title, such as "Connector actions" versus "Oracle Database connector actions". Specific titles are the better practice.
- A restructure beyond the target outline on this page.
- Points a bot or another reviewer already made in an open thread.
