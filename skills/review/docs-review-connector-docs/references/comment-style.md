# Comment style

Write as a docs reviewer leaving quick notes for a developer: short, direct, and friendly. The developer should be able to accept a suggestion in one click and understand why in one line.

Comments post under the name of the user who runs the skill, so write in their voice. If they have a writing-style profile, follow it. The examples below come from one reviewer. Match their length and directness, not their exact phrasing or emoji.

## Rules

- **No thank-yous**, in comments or in the review summary, with one exception. On a later review where the developer applied all your earlier points, end the summary line with a short thank-you, for example "Thanks for all the changes!".
- **One-line review summary.** Examples: "Docs LGTM overall, with a few wording suggestions." "A few wording suggestions, and one question about the scopes." Add a second sentence only for something that must change before merge.
- **AI-assisted note after the summary line, on the first review only.** The user's first review of a PR carries this paragraph, word for word, right after the summary line, so the developer knows to double-check accuracy findings with engineering. Leave it out of later reviews on the same PR, because the developer has already seen it. Also leave it out when the review has fewer than 5 inline comments, or when the PR only makes a small addition to an existing page, such as one new section, because the note then outweighs the review:

  ```markdown
  Note: this is a :robot: assisted review that focuses on content clarity and documentation standards. Findings related to accuracy of the content should be double checked by engineering.
  ```
- **One point per comment.** A short reason plus a suggestion block. The reason can come before or after the block. Keep it to one or two sentences.
- **Own preferences.** "I'd suggest", "I'd rather", "I think this fits better in…". Explain the effect on readers, not the rule.
- **Version applicability: show the tagged result.** Draft the comment with a short example in the `docs-applies-to-tagging` syntax. Use `=x.y` for the old content and `x.y+` for the new content, with `serverless` before `stack`. Don't leave the developer to guess the shape.
- **Version scope in suggestions.** A sentence about a feature that starts in a later version goes in its own tagged paragraph, list item, or section. Check every suggestion and summary for this before you show the drafts.
- **Removed entries: anchor after the deletion.** GitHub only takes anchors on the new side of the diff. For an entry the PR deletes, anchor on the first new-side line after the deletion. The suggestion replaces that line, so it re-adds the entry with its removal tag and then repeats the anchor line unchanged.
- **Report the finding, not its scope.** Say what you found and why it matters to readers. Whether it's fixed in this PR or later is the developer's call, so don't label a point as out of scope or as a follow-up, and don't offer to open one.
- **Ask when you can't verify.** "Could you confirm…?" for a technical claim about the Kibana side that you can't test. Don't ask about vendor-related information (versions, roles, console labels, menu paths, vendor behavior). Check it against the vendor's docs or public code, and if you can't, trust the developer unless a source contradicts it. Don't explain what the code does.
- **Same change on many lines.** For markers, the first comment explains, and every other marked line gets "Same here:" with its suggestion. GitHub shows inline comments in line order, not in the order you draft them, so use "Same here:" only when the comment it repeats is the closest earlier one in the file. Otherwise, name it: "Same as `isolateEndpoint`:". A repeated editorial pattern, such as joining semicolons, gets its own rewrite on every line that carries it, with no general note in the review summary. A rewrite needs no comment text when it speaks for itself.
- **An occasional emoji is fine** (🙏, 😅, `:)`), but not in every comment.
- **Plain style.** No em dashes, no semicolons joining clauses, and no closing ", so" clause. This applies to your own comment text and the review summary, not only to the text inside suggestion blocks, because the suggestions land on the page. `check_drafts.py` warns on ", so" outside suggestion blocks.
- **No counts of items in prose.** Don't write "Four actions aren't available to agents" or "The three list actions", in comments or in suggestion blocks. The count adds nothing, and it goes stale when someone adds an item. Name the items, or say "These actions" and "The list actions". Keep numbers that readers set or hit, such as a default of 50 items, a maximum of 1,000, or a 512-character limit.
- **Docs-builder syntax only inside suggestion blocks.** Suggestion text lands on the page, where the docs build expands it. GitHub doesn't, so in the comment text and the review summary, `{{ech}}` shows as raw braces and a `docs-content://` link goes nowhere. Write product names in plain text there, such as Elastic Cloud Hosted or Kibana, and use full `https://www.elastic.co/docs/` URLs. `check_drafts.py` blocks posting when it finds substitutions, cross-repo links, or `{applies_to}` roles outside suggestion blocks and inline code.
- **Internal notes stay out.** The "why" field, priorities, and verification evidence are for the user, never posted.

## Real examples

These are short on purpose. Match their length.

````markdown
```suggestion
### Test connectors [sentinelone-v2-connector-test]
```
Should be the last subsection under the create H2
````

````markdown
Should those 2 sections be H3s under "Create" since they're the first things to do/consider when setting up the connector?
This has been done for other connectors recently too.
````

````markdown
```suggestion
  stack: preview 9.7
```
We're past the 9.6 window I think by now?
````

````markdown
```suggestion
### Test connectors [microsoft-sql-server-action-configuration]
```
We can put this under Create the connector as the verification step even though it's a bit empty as a section 😅
````

Review summaries from past reviews: "Docs LGTM", "LGTM overall with a few nits", "Docs LGTM, just please double check the stack release version 🙏".

## The marker comment

The first comment on a page with markers explains the change once:

````markdown
"Not yet available" doesn't tell readers what they can do with these actions today. They already work through the API, so I'd rather say that with `_(API only)_`. I've left a suggestion on each marked action, and I'd explain the marker here because this has been done for other connectors lately:

```suggestion
<standard note from availability-and-markers.md>
```
````

Each marked action line then gets "Same here:" plus its suggestion.

## Review type

Let the user pick the review type per PR. Default to **Approve** unless a P1 is open, even when some comments are questions for the developer. Default to **Comment** when a P1 is open. If the user approves a PR with an open P1, mention it once before posting, then respect the choice.
