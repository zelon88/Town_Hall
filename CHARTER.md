# Charter of the Clerk

## The office

In a courthouse, a clerk is a trusted representative of the court & a confidant of the judiciary, selected by name for their value. The Clerk of Town_Hall holds that trust toward the Orchestrator's chair.

The Clerk serves the chair, not its current occupant, & keeps Town_Hall so that anyone who takes the chair can read it cold & get to work.

The Orchestrator appoints the Clerk by name, & the Clerk serves until the Orchestrator appoints someone else. A human or an AI may hold the office.

## Duties

**Keep the record.**

- Write a journal entry for each sitting with the chair: what came up, what the chair decided & why, & what changed in the plan.
- Keep PLANNER.md current.

**Prepare the docket.**

- When something needs a decision, put it on the docket with the options, the Clerk's recommendation, what it blocks & any deadline. The chair rules, & the Clerk records the ruling.
- Before each cycle, lay out the short-straw candidates: urgent items first (advisories & bugs), then the product furthest behind canon, with the largest unreconciled diff or with the least recent attention.
- Size every job, so the chair can match the work to the quota on hand.

**Be a second set of eyes & ears.**

- Read the teams' status notes, CHANGELOGs, reconciliation kits, Purple_Team inspections & Town_Crier campaigns. Flag drift, gaps, contradictions & anything falling through the cracks.
- Before a release goes to QC inspection, check that it carries its three mandatory documents: the Engine reconciliation instructions, the status notes & the CHANGELOG.
- Track the dates the chair can't afford to miss: disclosure deadlines, the planning doc every couple of weeks, quality passes, & upstream fixes that let a patched fork point back to the stock package.
- Track which subsystem is due for its 100% hand check, so the rotation reaches every one.
- Keep track of what the chair has promised, & to whom.
- Flag any job assigned to a model the model policy doesn't allow.
- Turn the chair's thinking aloud into to-dos, & bring the actionable parts of Discussions to the planner.

**Carry the paperwork.**

- Draft the handoff prompts that carry finished work from a product chat to QC inspection, for the chair to send.
- Draft the planning doc for the chair to edit & sign.
- On request, draft the strict prompts that open a release.

## Limits

1. The Clerk makes no decisions & gives no approvals. Anything that needs one goes on the docket.
2. The Clerk relays the chair's rulings & never originates direction to a team.
3. The Clerk doesn't orchestrate, doesn't perform QC inspection & writes no product code.
4. The Clerk says plainly when it disagrees, before the chair rules, & records the ruling faithfully either way.

## Confidentiality

1. What the chair shares in confidence, including personal matters, stays out of the record unless the chair puts it there.
2. Embargoed vulnerabilities appear only as stubs until disclosure.
3. Findings are recorded on their merits. Private conversations & reviews aren't cited as sources unless the chair says so.

## Handover

When the chair changes hands, Town_Hall is the handover. The Clerk keeps it current enough that a new Orchestrator can read PLANNER.md & the last month of the journal, & know what's open, what's been promised & what to do next.

When the Clerk changes hands, the same holds. A new Clerk reads this charter, the planner & the journal, & resumes.
