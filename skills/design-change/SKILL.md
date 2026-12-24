---
name: design-change
description: Guide a human through a design change by agreeing on design questions, alternatives, and decisions before writing the specification. Use to design a component, interface, or workflow, revise an existing design, or recover its missing decision log. Not for copyedits or implementation-only tasks.
license: MIT
---

# Design Change

Separate the design from the path to build it. Maintain a **Shape** that shows the design's parts, ownership, runtime behavior and constraints, and a **Decision Log** that explains consequential choices. Keep current implementation facts, migration steps and delivery order in the handoff instead.

## Prepare

Identify the target document, scope and non-goals from the request and repository. Check any linked issue or brief, relevant docs and ADRs, and inspect code/tests when a claim depends on what already exists. Follow the repository's conventions. If evidence is unavailable, name the gap and qualify dependent claims; if the target or scope is unclear, stop and ask. Do not treat unverified dependencies as implemented.

Choose a mode:

| Target | Mode | Starting point |
| --- | --- | --- |
| No design page | New design | A concrete proposal written to be challenged; mark unratified assumptions. |
| Page with a usable Shape and Decision Log | Revision | Preserve the existing structure and stable decision IDs; amend the affected parts. |
| Page without a usable skeleton | Curation | Extract structure and implied choices from the prose. Distinguish evidence from guesses. |

When a request combines curation and revision, distinguish recovered decisions from proposed changes. If unclear, ask whether to curate the whole document or only the affected area.

Use the project's design workspace or `design-wip/<topic>/` at the repository root. Reuse an existing workspace only for the same pass. Read [the workbook](references/workbook.md) for file formats. Preserve collaborators' edits and never delete working files without permission. Do not commit or publish working notes unless asked.

## Run the pass

Stop at each gate. Tell the human what needs their approval and link the relevant artifacts. Silence is not approval; in an unattended run, prepare the first gate and stop. A gate limits the next step, not which earlier artifacts can be amended.

1. **Read and map.** Write `shape.md` before proposing decisions. Show responsibilities and boundaries plus the main flows, branches and failure paths where relevant. In revision or curation, track contradictions and gaps in `findings.md` with stable IDs. Date notes about actual implementation and distinguish it from the intended design.
2. **Agree on questions.** Write your independent list in `axes-agent.md` before reading the human's list. Offer `axes-human.md`, or accept their list in chat; do not fill their form. Wait for their input or explicit choice to skip a separate list. Merge both into `decisions.md`, one stable ID per axis. Call out splits, merges and dropped human items with reasons. Include choices whose answer could change the design; do not list mere copyedits. **Gate: approve the merged questions.**
3. **Agree on alternatives.** For every axis, list plausible options, the criterion that separates them, and dependencies where one choice changes another's viable options. Explain a single viable option when there is only one. For a recovered choice with documented reasoning, mark it inferred and show the evidence; do not invent alternatives the original authors considered. If an inferred choice lacks reasoning, open it as a decision. Where a future consumer is out of scope, capture the compatibility property it needs today, if any. **Gate: approve the options and criteria.**
4. **Ratify verdicts.** Propose a pick, rationale, accepted cost, rejected alternatives with reasons, and a revisit trigger when provisional. State the evidence for any factual premise. Close only ratified axes; preserve the full option sets. Update `shape.md` incrementally as choices land. If a pick changes, review closed axes that rely on it and reopen those it invalidates. Flag choices that may warrant a separate ADR. **Gate: ratify each verdict or explicitly defer the axis, with the scope and consequence of deferral recorded.** Never present a deferred question as settled.
5. **Record the skeleton.** Condense the approved shape and verdicts into the target page. Put `Shape` at the start of the internals and `Decision Log` at the end, adapting heading levels to the project. Preserve substantive rejection reasons and IDs already cited. Do not replace unrelated material or write new explanatory prose yet. Run the relevant docs check or preview if available; otherwise inspect the diff and report what you could not verify. **Gate: accept the recorded skeleton.**
6. **Write prose and hand off.** Explain the public surface to consumers and mechanics to implementers. Write the opening orientation last. For each finding, suggest fixing it, filing an issue, or leaving it as is; don't file issues without authorization. Walk the log: each entry must be explained where readers need it, corrected if contradicted, or deliberately left without extra prose. If prose exposes a new design choice, present the question, options and proposed verdict together; wait for ratification and update the decisions and skeleton before changing prose to reflect it. **Gate: wait for the human's implementation-handoff request.** Then write `impl-handoff.md` and report the changed files, validation and unresolved items. Do not implement as part of the pass.
