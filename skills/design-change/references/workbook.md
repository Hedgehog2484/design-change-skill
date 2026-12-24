# Design workbook

Working files are the record of a pass. Link to them in chat rather than pasting copies. Edit shared files in place. Keep existing identifiers when moving items between states, and use one line per paragraph so diffs reflect actual changes.

## Shape (`shape.md`)

Choose the lightest format that shows the whole design. A short list is enough for a small component; for a workflow, show transitions and alternative paths. At minimum, consider these dimensions and mark any material uncertainty:

- **Structure:** actors, components and artifacts; who owns each state or responsibility.
- **Behavior:** what triggers the flow, where it branches and what happens on failure.
- **Rules:** constraints the flow must preserve. Name where mechanisms and data live.

Keep rationale and rejected alternatives out of the shape. In a new design, be specific enough to invite disagreement; mark proposed behavior as such until approved. During recording, shorten the working map without losing boundaries or failure paths. Leave renderer-dependent diagrams out unless the project already supports them.

## Question lists and findings

Use a simple independent list such as `1. Retry ownership — which process schedules retries after a failed delivery?`. If offering a human form, provide a heading and a clearly marked example, then let the human edit it. Freeze the two independent lists after the merge; keep the merged list live in `decisions.md`.

In `findings.md`, one entry per discrepancy is enough: `FN-01` · document location · what disagrees or is missing · consequence · suggested disposition. Keep the ID even if the finding is resolved.

## Decisions (`decisions.md`)

Keep groups for **Open**, **Inferred**, **Ratified**, and **Deferred**, with a count at the top. Assign stable IDs such as `A1` to the merged questions. Add fields as each stage progresses; don't overwrite the original alternatives when closing a block.

```markdown
### A1. Retry ownership

Question: Who schedules another attempt after a transient delivery failure?

Options:
- Queue worker schedules a delayed attempt.
- Caller retries from its request path.

Criterion: Retry attempts must survive caller disconnects without blocking requests.
Depends on: A2 — whether delayed delivery is available in the existing queue.
Evidence: Link to the test or queue documentation verifying delayed delivery.

Pick: Queue worker schedules a delayed attempt.
Because: The queued attempt can continue after the request ends.
Accepting: An additional queue job per retry.
Rejected: Caller retries — disconnects interrupt the retry flow.
```

This example shows a complete block; before the verdict stage, leave the pick and rationale blank. If evidence is missing, call it out and avoid closing the axis on that premise. For curation, distinguish explicit historical reasons from newly proposed ones. Deferred axes should name what remains open, why it is outside the current scope, and any condition for revisiting it.

## Published Decision Log

Use existing decision IDs and layout if the repository has a convention. Otherwise use a short topic prefix plus a sequence, for example `NOTIFY-01`, separate from workspace IDs. Record the choice and its decisive reason, adding costs, alternatives with rejection reasons, and a revisit condition when relevant. Merge entries only if they'd usually be reconsidered together. For a reversal after publication, keep a pointer under the old ID and give the replacement a new ID; carry forward any still-valid clauses.

## Implementation handoff (`impl-handoff.md`)

- Design page and ratified decision IDs.
- Dated current state: what exists, what is design-only, and what was not verified.
- Implementation order, compatibility or migration steps, and validation to run.
- Deferred decisions, remaining findings, assumptions, and external dependencies.
