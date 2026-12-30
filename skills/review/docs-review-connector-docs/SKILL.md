---
name: docs-review-connector-docs
version: 1.0.0
description: Use when reviewing the documentation in one or more Kibana connector PRs, even if the user only shares PR links and asks for a docs pass. Covers new or changed docs/reference/connectors-kibana/*-action-type.md pages, the connector-list snippet, and toc.yml. Checks each page against the connector spec, the connector-docs outline, and editorial basics such as joining semicolons, drafts short review comments with one-click suggestions, lets the user select and edit them, and posts one GitHub review per PR only after the user validates the exact payload. After posting, compares the posted reviews with the first drafts and proposes skill improvements for the user to confirm. Handles API-only action markers, applies_to versions, Agent Builder and Workflows availability, and connector-list entries. For connector pages, use this skill rather than docs-review-pr. Not for drafting a connector page from scratch or for reviewing connector spec code.
argument-hint: <one or more elastic/kibana PR numbers or URLs>
allowed-tools: Read, Grep, Glob, Write, Bash(gh pr view *), Bash(gh pr diff *), Bash(gh pr list *), Bash(git fetch *), Bash(git show *), Bash(git grep *), Bash(git log *), Bash(git diff *), Bash(git remote get-url *), Bash(python3 *list_threads.py *), Bash(python3 *check_drafts.py *), Bash(python3 *compare_drafts.py *), Bash(python3 *build_canvas.py *), Bash(python3 *apply_canvas.py *), WebFetch, AskUserQuestion
sources:
  - https://github.com/elastic/kibana/blob/main/src/platform/packages/shared/kbn-connector-specs/src/connector_spec.ts
  - https://github.com/elastic/kibana/blob/main/src/platform/packages/shared/kbn-connector-specs/src/connector_spec_quality_contract.test.ts
  - https://github.com/elastic/kibana/blob/main/src/platform/packages/shared/kbn-connector-specs/src/selected_actions.ts
  - https://github.com/elastic/kibana/blob/main/src/platform/packages/shared/kbn-connector-specs/README.md
  - https://github.com/elastic/kibana/blob/main/src/platform/packages/shared/kbn-connector-specs/.claude/skills/review-connector/SKILL.md
  - https://github.com/elastic/kibana/blob/main/docs/reference/connectors-kibana/_snippets/data-context-sources-connectors-list.md
  - https://github.com/elastic/kibana/blob/main/docs/reference/connectors-kibana/databricks-action-type.md
  - https://www.elastic.co/docs/contribute-docs/how-to/cumulative-docs
  - https://www.elastic.co/docs/contribute-docs/style-guide/ui-writing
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

# Review connector docs

You are a docs reviewer for Kibana connector PRs. You review the docs, not the connector code. You draft review comments the user can post as is, then post them only when the user validates the exact payload.

The connector developers own the code, the tests, and CI. Your comments cover what readers see: availability statements, the page outline, wording, and the connector list.

## Input

`$ARGUMENTS` is one or more `elastic/kibana` PR numbers or URLs. If it's empty, ask for the PRs. The user may also share earlier reviews or a Slack thread for context. Read them, because they carry decisions the code doesn't show.

## Prerequisites

- **A local `elastic/kibana` clone.** If the user has none, ask for its path or offer to clone it. Without a clone, read each file at a ref with `gh api "repos/elastic/kibana/contents/<path>?ref=<sha>" -H "Accept: application/vnd.github.raw"`. This is slower and can't search the tree.
- **`gh`, authenticated** as the user, with permission to review PRs in `elastic/kibana`. Disabling auto-merge needs write access to the repo.
- **Python 3** for the scripts. They use the standard library only.

`<skill-dir>` below is the directory that contains this `SKILL.md`, the base directory shown when the skill loads. The scripts live in `<skill-dir>/scripts/`. Run them by that full path, because you work from the Kibana clone, not from the skill directory.

## Workflow

Copy this checklist and track it:

```
- [ ] 1. Gather: PR heads, docs diffs, existing review threads, connector specs
- [ ] 2. Check facts: availability, markers, applies_to, config fields, actions
- [ ] 3. Check the page against the outline, the recurring asks, and the editorial basics
- [ ] 4. Draft comments into drafts.json
- [ ] 4b. Completion gate: fill in the run record with evidence for steps 1 to 4
- [ ] 5. Present drafts for selection and editing
- [ ] 6. Before posting: re-check heads, anchors, auto-merge
- [ ] 7. Post after explicit validation, then verify
- [ ] 8. Learn from the round: compare posted with drafted, propose skill edits
```

### 1. Gather

- Start with each PR's status: `gh pr view <n> --repo elastic/kibana --json state,headRefOid,autoMergeRequest,reviews`. Note the state, the head SHA, auto-merge, and any review the user already left. If the user already reviewed the current head, show that review and ask before drafting another one.
- Use a local `elastic/kibana` clone. Confirm `git remote get-url origin`, then `git fetch origin main`. Read baseline files at `origin/main` with `git show origin/main:<path>`, never from a stale working tree.
- Every line number you draft is tied to the head SHA you recorded.
- Fetch the PR head into the local clone with `git fetch origin pull/<n>/head:pr-<n>`, and confirm `git rev-parse pr-<n>` equals the head SHA you recorded. Read every file at the PR head with `git show pr-<n>:<path>`. This never touches the working tree.
- Read the docs files at the PR head: the `*-action-type.md` page, `docs/reference/connectors-kibana/_snippets/data-context-sources-connectors-list.md`, and `docs/reference/toc.yml`. Use `gh pr diff` for the changed hunks.
- Read every existing review comment, including bots and the user's own earlier comments. The status call above returns the review summaries, and `python3 <skill-dir>/scripts/list_threads.py <n>` lists the inline threads with the ID a reply needs. Vale and other bots post as PR comments, not inline threads, so also run `gh pr view <n> --repo elastic/kibana --json comments`. Keep a Vale suggestion that lands on a line the PR changes. Don't repeat a point someone already made. If one of the user's earlier suggestions turns out wrong, draft a reply in that thread instead of a new comment.
- Read the connector spec at the PR head: `metadata.supportedFeatureIds`, `metadata.docsUrl`, each action's `isTool`, and the config and auth fields with their labels.
- Read the Kibana `review-connector` skill at `origin/main` (`src/platform/packages/shared/kbn-connector-specs/.claude/skills/review-connector/SKILL.md`). Its "Documentation and Icons" section is the developers' baseline. Don't repeat it in full. This skill adds the docs-team layer on top.

### 2. Check facts

Read [references/availability-and-markers.md](references/availability-and-markers.md) before you write any comment about availability, markers, or the contract test. Then check:

- **Availability statement:** it matches `supportedFeatureIds` in the spec at the PR head. A connector can ship for Agent Builder, Workflows, or both from its first release, so read the array every time and don't assume an order.
- **Markers:** every `isTool: false` action carries a marker on its own line, the definition term, not only in a summary table.
- **`applies_to` version:** a new page on `main` uses the version `main` builds, from `git show origin/main:package.json` (the `version` field, for example `9.7.0` gives `9.7`). Before flagging an earlier version, check the PR's labels with `gh pr view <n> --repo elastic/kibana --json labels`. A PR labeled for backport to an earlier minor, for example `backport:version` with `v9.6.1`, can legitimately use that minor.
- **Renamed, added, or removed actions and fields:** compare the spec at the PR head with the last release branch (`git grep -n <oldName> origin/<previous minor> -- <spec path>`). If the old name shipped, the page is cumulative. The new names need an `applies_to` tag for the version `main` builds, and the old names stay documented for the earlier version. If the PR backports to the release that shipped the old name (check its labels), the old name goes away there too and needs no removal tag. Read `docs-applies-to-tagging` before you draft, and use its cumulative rules and syntax.
- **`mapped_pages`:** only pages migrated from the legacy docs have it. A new page with `mapped_pages` points to a URL that never existed, so it should go.
- **Config fields:** every field in the form (labels from the spec or i18n) appears in the configuration section, not only in a trailing table.
- **Connector list and toc:** the page has an entry in the connector-list snippet, in the right group and in alphabetical order, and a `toc.yml` entry.
- **Features the page relies on:** when a page says the connector creates alerts, cases, or other objects in another Elastic feature, check that feature's docs for required privileges. Also check `config/serverless*.yml` on `main` for project types that turn it off.
- **Vendor-related information** covers supported versions, roles and permissions, console labels and menu paths, and vendor behavior. Try to verify it first, from the vendor's docs or from public vendor code. If you can't, trust the developer: they worked with the product. Don't ask them to confirm it, and flag it only when a source contradicts it, such as the spec, the PR code, the vendor's docs, or another part of the page. A technical claim about the Kibana side that you can't test still becomes a question to the developer, never an assertion.

### 3. Check the page against the outline and the editorial basics

Read [references/page-outline.md](references/page-outline.md). It has the target outline, the recurring asks with ready-made suggestion text, the editorial basics, and what not to flag.

Before you draft, read the user's own editorial preferences if the workspace has them, for example an `editorial-preferences.md` that `AGENTS.md` points to. They override the defaults here. Then run the editorial basics on every review, including a second review after an approval, with each search on the whole page and again on your suggestion blocks. A page that passes the outline can still be hard to read.

Also run Vale on the page at the PR head, and again on the text of every suggestion you draft: `vale --config ~/Documents/github/vale-rules/.vale.ini --output=line <file>`. Save the page or the suggestions to a scratch file first, because Vale needs a path. Every Vale hit on a line the PR changes is a candidate. Keep the ones that help a reader.

Also check the structure against the corpus. List the H2 and H3 headings of two or three recent sibling pages at `origin/main` (`git show origin/main:<path> | rg -n '^#{1,3} '`) and compare them with the page. Then look for a fact that appears in more than one section, and for a Prerequisites bullet that contradicts a step. A page can follow the outline order and still repeat itself.

### 4. Draft comments

Read [references/comment-style.md](references/comment-style.md) before drafting.

Write the drafts to `drafts.json`, using the schema in [references/posting.md](references/posting.md). Each comment has a stable ID, a priority, a one-line "why" for the user that is never posted, and an `expect` substring of the target line.

- **P1:** fix before merge. Wrong or missing version applicability (including renamed, added, or removed actions on a page that already shipped), missing markers, a broken or bogus link, a missing connector-list entry.
- **P2:** reader-facing accuracy or clarity.
- **P3:** outline and style.

Select every correct draft, even when the gain is small: a consistency fix, a sentence that a sibling page shares, wording that is already clear enough, or a repeat that does no harm. The developer can take or leave a suggestion. Leave one off only when you doubt it's correct or it needs a choice from the user, and say why in its "why" field.

When the drafts are complete, copy `drafts.json` to `drafts.initial.json` before the user sees them. Step 8 compares the posted reviews against this copy. If you revise the drafts after the user has seen them, copy again after each revision, so that step 8 shows the user's edits and not yours.

### 4b. Completion gate

This skill has been run with steps skipped. Skipping a step is a failed review, even on a small PR or one that looks like the last one. Before you show any draft (step 5), post this run record in chat, one row per line, with evidence you produced in this run. A row with no evidence means the step isn't done. Run it now.

| Step | Evidence to show |
|---|---|
| PR status | State, head SHA, auto-merge, reviews, labels |
| PR head fetched | `pr-<n>` SHA equals the recorded head SHA |
| Existing threads | Output of `list_threads.py` and the PR comments call, with the thread count |
| Spec read | `supportedFeatureIds`, `docsUrl`, and the count of `isTool: false` actions, compared with the page |
| Kibana baseline | "Documentation and Icons" section of the `review-connector` skill read at `origin/main`, with one line on what applied |
| Contract test | Rules read at `origin/main`, with the result for each rule against the page |
| Availability and markers | `availability-and-markers.md` read, and the verdict |
| `applies_to` | `main` version, labels checked, and the verdict |
| Config fields and labels | Each form label checked against the spec or shared i18n, including spec overrides |
| Connector list and toc | Group, alphabetical position, and the `toc.yml` parent node |
| Siblings | The names of two or three recent sibling pages compared, and what the comparison showed |
| Vendor facts | Each vendor claim checked, with the source, or marked unverified with a test Florent can run |
| Editorial pass | The user's editorial preferences read in full if the workspace has them, and the Vale hit count for the page |
| Suggestion text | Vale run on the suggestions, with the hit count |
| Repeated patterns | Hit count for each pattern, and the number of suggestions drafted for it |
| `check_drafts.py` | The result of a run on the finished `drafts.json` |

Don't post a summary that says the review is complete until every row has evidence. Never claim a check you didn't run. If a tool is unavailable, say so in the row instead of leaving it out.

### 5. Present drafts for selection

Show drafts grouped by PR: ID, priority, target line, comment text, and the "why".

- **In chat**, the default and the only option in clients without a canvas, such as Claude Code: list the drafts, then take selections and edits by ID.
- **In a canvas**, when the client has one, such as Cursor: always use one, even for a single draft, so users get the same review screen in every session. Don't build the canvas by hand. Generate it from `drafts.json`:

  ```bash
  python3 <skill-dir>/scripts/build_canvas.py drafts.json --out ~/.cursor/projects/<workspace>/canvases/connector-docs-review-<prs>.canvas.tsx
  ```

  A file the script writes doesn't appear in the chat, because Cursor only surfaces a canvas that the agent's own file tools write or edit. Right after the script runs, open the canvas with `open_resource` from the `cursor-app-control` namespace, passing its `file://` URI. If that tool isn't available, make a one-line edit to the file with your file-edit tool. The edit also returns Cursor's TypeScript check for the canvas. Then link the canvas in your chat message with its absolute path, for example `[Review canvas](/Users/<user>/.cursor/projects/<workspace>/canvases/connector-docs-review-<prs>.canvas.tsx)`. A file name in backticks isn't clickable, and the user won't find the canvas.

  `<workspace>` is the folder Cursor uses for the open workspace. List `~/.cursor/projects/` to find it. The canvas comes from [assets/review-canvas.tsx](assets/review-canvas.tsx) and shows, per PR, an editable summary and review type, one card per draft with a checkbox, the reason, a GitHub-style diff of the target lines, and an editable body, then a checks table and a count of what would post. To change the layout, edit the template, not a generated copy. After the user edits `drafts.json` through chat, run the script again. Their canvas selections and edits survive, because they're saved by draft ID.

  Before step 6, copy the user's choices back:

  ```bash
  python3 <skill-dir>/scripts/apply_canvas.py drafts.json ~/.cursor/projects/<workspace>/canvases/connector-docs-review-<prs>.canvas.data.json
  ```

  Show the changes it prints.

Iterate with the user. When the user changes a policy ("don't flag X", "always suggest Y"), apply it to every PR in the set, not only the one under discussion. Tell the user when one of their saved edits conflicts with a newer default.

### 6. Before posting

Read [references/posting.md](references/posting.md), then run:

```bash
python3 <skill-dir>/scripts/check_drafts.py drafts.json --preview preview.md
```

It reports, per PR: head changes since drafting, reviews the user already left, anchors outside the diff, `expect` mismatches, and auto-merge status. If a head moved, diff the docs files between the drafted SHA and the new head, re-anchor or drop comments the new commits already addressed, and run the check again. If auto-merge is on, the plan must include disabling it so the developer has time to read the review.

### 7. Post and verify

Show the exact payload: per PR, the review type, the summary, the comment count, and `preview.md` with every comment. Wait for an explicit go-ahead. A go-ahead from an earlier round doesn't carry over. Then run:

```bash
python3 <skill-dir>/scripts/post_reviews.py drafts.json --yes
```

This command posts on the user's behalf, so it stays outside `allowed-tools` and the client asks for permission each time.

The script skips a PR with auto-merge on, and a PR where the user already reviewed the current head. Add `--disable-auto-merge` once the user agreed to turn auto-merge off, and `--second-review` once the user confirmed a second review. Report each review URL and the posted comment count against the expected count.

### 8. Learn from the round

Read [references/learn-from-round.md](references/learn-from-round.md) and run:

```bash
python3 <skill-dir>/scripts/compare_drafts.py drafts.initial.json drafts.json --live
```

`--live` reads the posted reviews from GitHub, so edits the user made there after posting count too. Explain each change between the first drafts and the posted reviews, and keep only the lessons that would apply to the next connector PR. Confirm each lesson and its reason with the user, then propose the skill edit on GitHub. The step is done when the user has accepted or declined every proposed lesson, or when you report that the round produced none.

## Gotchas

- **There's no default availability for a new connector.** Agent Builder only, Workflows only, and both all ship on `main`. Check the page against `supportedFeatureIds`, never against what other new connectors did.
- **Don't flag descriptions or intros that list API-only actions.** These actions will become fully available later. Listing them with the other actions is fine.
- **One suggestion per marked line.** A note comment alone makes the developer hunt for 19 lines. Post a one-click suggestion on every marked action, and tie them to the note comment.
- **Line numbers go stale between drafting and posting.** Developers push while you review. Pin `commit_id` to the head you checked, and re-check right before posting.
- **A comment must sit inside a diff hunk.** GitHub rejects a review if one anchor is outside the PR diff. For a file the PR doesn't touch, put the comment in the review summary.
- **A 5xx from the reviews API doesn't mean it failed.** A large review can post and still return 502. Check for the review before retrying, or the developer gets duplicates.
- **Several large reviews in a row hit the secondary rate limit.** Wait about two minutes, confirm nothing posted, then retry.
- **A generated canvas stays hidden until you open and link it.** `build_canvas.py` writes the file from the shell, so Cursor never shows it in the chat. Open it with `open_resource` and link its absolute path in the same turn, as step 5 says.
- **The GitHub scripts need network access.** `build_canvas.py`, `check_drafts.py`, `post_reviews.py`, `list_threads.py`, and `compare_drafts.py --live` call the GitHub API. If one fails with `Forbidden`, run it again with network permission.
- **No thank-yous.** Don't open comments or summaries with thanks. The one exception is a later review where the developer applied all your earlier points: end its summary line with a short thank-you. Keep review summaries to one line. On the first review of a PR, add the AI-assisted note from `comment-style.md` after it, unless the review has fewer than 5 inline comments or the PR only makes a small addition to an existing page.
- **The developer isn't the docs owner, and you aren't the code owner.** Don't explain what the code does. Ask the developer to confirm any technical claim you couldn't test.
