---
name: iterate-one-by-one
disable-model-invocation: true
argument-hint: '[eager] [list source, e.g. "PR comments" or "review ticket ABC-123"]'
description: Use when the user wants to go through a list of items one at a time and decide each one, such as code review findings, PR comments, review or grammar feedback on a text, or review points on a ticket. The user invokes it by name, optionally with instructions that say how to produce the list, or with the word eager to carry out each decision right away instead of after the last item.
---

# Iterating a list one item at a time

The user decides every item. You show one item per message as a full card, record the decision, and move on. What was decided gets carried out after the last item (`deferred`, the default) or right after each decision (`eager`).

Some steps below depend on what your client can do. Each one names the capability, what to do when you have it, and what to do when you don't. Use the better option whenever your client offers it.

## 1. Get the list

- Arguments say how to produce the list (`review ticket ABC-123`, `code review`, `PR comments`): do that first, using the skill or tool that fits. No arguments: the list is the one already in the conversation. If it is unclear which list is meant, ask.
- One item is one decision. Split a finding that bundles independent changes ("smaller style points: A, B, C" is three items). Merge duplicates.
- Check each item against the actual code or text before you show it, so the recommendation is yours and not the reviewer's. An item that turns out to be wrong stays in the list, with that said on its card.
- Keep the source order unless the items carry a severity; then most severe first.

## 2. First message

A numbered index of all items, one line each, with the total and the current mode. Then the card for item 1 in the same message.

## 3. The card

Every item is shown in this shape, every time, including when it is shown again:

```
**Item 3/12 · <short title>**            ← add "(shown again, decided: fix)" or "(moved to end earlier)" when true
**Where:** <file and line, or the place in the text, or thread author and link>
**Problem:** <what is wrong and why it matters; for a comment written by someone else, quote it verbatim first>
**Context:** <the code or passage itself, enough to decide without opening anything>
**Proposal:** <the concrete change, as a diff>
**Options:**
1. <Accept proposal>
2. <a real alternative, when there is one>
3. Don't fix
4. Skip
5. Move to end
**Recommendation:** <option number, and the reason in one sentence>
```

- **Where** for code is the repo-relative path and line.
  - If your client renders markdown links to files as clickable links, write a link: `[src/app.ts:42](src/app.ts:42)`.
  - Otherwise write the plain location: `src/app.ts:42`.
- **Proposal** for a text is always a `diff` block with the old and the new wording:
  ```diff
  - The migration effected around 40 components.
  + The migration affected around 40 components.
  ```
  For code it is a diff of the change. For a PR comment it is the code change (or "no code change") plus the reply exactly as it would be posted and whether the thread gets resolved.
- **Options** fit the item: name them after what they do here ("Use simple past", "Reply without changing code"). Skip and Move to end are always there. Skip leaves the item undecided on purpose; Don't fix is a decision.
- **Recommendation** is always one of the listed options. If the item is wrong, recommend Don't fix and say why.

### Letting the user pick

Always show the full card as text first. Then:

- If your client has a tool that asks the user a question with clickable choices, use it with the card's options, the recommended one first. While the dialog is open the user may see only the dialog and not the card above it, so the dialog has to carry what is needed to decide:
  - The question names the item and stands on its own: `Item 3/12: wrong verb in docs/migration.md:14. Which change?`
  - Each option carries its concrete change. If the tool can show content per option (a preview shown when the option is focused), put the option's diff there, or for a PR comment the reply exactly as it would be posted.
  - Keep the labels short and leave room for a free-text answer if the tool allows it.
- If the dialog can't show each option's change, don't use it. Then, and when your client has no such tool, end the message with the numbered options, and the user replies with a number or in their own words.

This holds every time you offer an item's options, also for a revised proposal on the same item ("accept, but keep the comma"): the revised diff is visible in the dialog, or there is no dialog.

## 4. Reading the user's reply

| The reply                                                          | What you do                                                                                                                                                                                |
| ------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Picks an option, nothing else                                      | Record it. Next message: one line `Item 3: <decision> — recorded`, then the next card.                                                                                                     |
| Picks an option and changes it ("accept, but keep the comma")      | Show the revised proposal for the same item and wait.                                                                                                                                      |
| Asks or discusses                                                  | Answer, stay on the item, end with its options again (revised if the answer changed your recommendation).                                                                                  |
| `back`, `previous`, `item 2`                                       | If the same reply already states the new decision, record it in place of the old one. Otherwise show that card again with its recorded decision and wait. Then continue where the run was. |
| Move to end                                                        | The item comes back after all others.                                                                                                                                                      |
| Unclear which option is meant                                      | Ask. Stay on the item.                                                                                                                                                                     |
| A bulk instruction ("accept all remaining typos", "skip the rest") | Apply it to the items it names, list them in one line each with the decision, continue with any that are left.                                                                             |

A bulk instruction only ever comes from the user. A hurry on their side ("be quick") shortens nothing: the next message is still one full card.

## 5. Modes

**deferred** (default). While items are open you change nothing: no file edits, no writes through tools or APIs, no posts. Reading and investigating is fine. Later cards take earlier decisions into account, for example by showing a passage as it will read after the changes already accepted.

**eager.** On when the arguments contain `eager` or the user asks for it at any point; off again when they say so.

- After recording a decision, carry it out before showing the next card, and put the result in the recorded line (`Item 3: fix — applied, tests pass`).
- When the user switches to eager in the middle, carry out the workspace changes recorded so far, then continue. Writes outside the workspace that were accepted before the switch stay pending for the proposal at the end, because their option did not say it writes.
- When a card's accepted option would write outside the workspace (post a PR reply, resolve a thread, update a ticket or a document through a tool), the option says so: `1. Accept — posts this reply now`. Accepting that option is the go-ahead for exactly that write.

Say the mode in the index, and in one line whenever it changes.

## 6. After the last item

Items moved to the end and skipped items the user wants to revisit come first. When none is open:

1. Show the result table: number, item, decision, status.
2. In deferred mode, carry out the decisions now. Changes inside the workspace need no further question; the decisions were the go-ahead. Then verify them:
   - If the project has its own build, lint or test commands (in its README, contributing guide, agent instructions or package scripts), run the ones that cover the changes.
   - If you can't find or can't run them, say exactly what was not verified.
3. Writes outside the workspace that are still pending (deferred mode) go into one numbered proposal with the exact text of each, and wait for the user's go-ahead.
4. Report what was done and what was left as it is.

## Keeping track

Keep a ledger of item, decision and status for the whole run, so that nothing gets lost in a long conversation.

- If you can write files, keep the ledger in a scratch file outside the project (your client's temporary or scratch folder) and update it with each decision.
- Otherwise keep it in the conversation: repeat the running table (number, item, decision, status) after every tenth item.
