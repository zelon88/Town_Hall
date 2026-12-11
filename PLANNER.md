# Planner

Non-binding. Kept by the Clerk, & the chair may strike anything.

Last swept 2026-12-10, from Purple_Team at `8e9814e`, each product's default branch & tags, & the latest status notes. Updated 2026-12-11: the chair's candidates (D11), then HRConvert2 v4.4.4 & v4.4.5 & HRCloud3 v1.1.3's re-inspection. Purple_Team's records are linked here, not restated.

## Where things stand

| Product | Default branch | Newest tag | Canon it carries | Next |
| :--- | :--- | :--- | :--- | :--- |
| HRProprietary | v5.1.4, pushed 12/10 | v5.1.1 | Is canon | Tag v5.1.4 (D3). Reconcile the products' `ur` changes. |
| HRConvert2 | v4.4.4 | v4.4.4 | v5.1.1 | v4.4.5, the canon sync to v5.1.4 with the renewals, passed inspection & is being released & tagged. |
| HRCloud3 | v1.1.2 | None | v5.1.1 | v1.1.3 passed re-inspection & [HOLD-0003][HOLD-0003] is lifted. It awaits its push, then v1.1.4, its canon sync. |
| HRProtect | v0.0.9 | None | v5.1.0 | Canon sync on Fable, after its open decisions (D6). |
| ScanCore | Not read | v2.0.0 | n/a | No status notes in the Project, so the Clerk can't see its state. |

## The 2027-01-01 deadline

Every dependency approval given in 2026 lapses on 2027-01-01 ([R-001][risk]). Canon v5.1.4 carries the renewals, [WO-0003][WO-0003]'s batches A to D, & passed re-inspection. What's left is getting them to users: WO-0003 is done when the products have taken them & R-001 is closed.

- **HRProprietary.** Its users on `'latest'` get the renewals when v5.1.4 is tagged. Under [SOP-005][SOP-005] that can be from about 12/17: a week on `main` with no new Major or Critical NCR, & a tested upgrade from tag v5.1.1.
- **HRConvert2** is the only application with tags, so its users on `'latest'` get the renewals only in a tag. v4.4.5 carries all 72 renewed sections & passed inspection, so its tag gets them there.
- **HRCloud3 & HRProtect** have no tags, so a push to the default branch before 01/01 reaches their users. HRCloud3's sync is v1.1.4, after v1.1.3's push. HRProtect's is a Fable bite from canon v5.1.0.
- **MeshLab & PyMeshLab** aren't renewed. In HRConvert2, PyMeshLab is the one approval left to lapse, & the 3D Model pipeline with it wherever current approvals are required, until [WO-0007][WO-0007] replaces it. v4.4.5's installation note tells administrators so, as WO-0007 asks.
- **Tool calibrations** lapse on 01/01 too, under [SOP-007][SOP-007], so January's releases would need recalibrated tools (D4).
- [WO-0008][WO-0008] gives approvals one expiry rule & one clock, so every reader lapses an approval at the same moment ([NCR-0017][NCR-0017]).

## Docket

Decisions awaiting the chair, the most pressing first. The Clerk recommends & the chair rules. D1 & D2 were ruled on 2026-12-10; D2's direct commits come back here once the format settles.

**D3. How the renewals reach `'latest'` before 2027-01-01**

- **HRConvert2's half is settled by v4.4.5's tag**, which the chair is cutting now.
- Canon's half remains: tag v5.1.4 from about 12/17, after a week on `main` & a tested upgrade from tag v5.1.1, or sooner if the chair lets the renewals skip the week, as a security fix does.
- The Clerk recommends keeping the week for canon. Nothing is gained by hurrying, & HRConvert2's users get the renewals from v4.4.5 either way.

**D4. Tool calibrations given in December**

- Every calibration lapses on the January 1st after it was given ([SOP-007][SOP-007]), the 29 canon tools calibrated on 12/10 among them. [NCR-0013][NCR-0013] item 4 suggests letting a late-year calibration run to the January 1st after next, as the December rule does for approvals.
- Blocks: registered evidence for January's releases.
- **Deferred by the chair on 12/10:** the tool calibration can wait.

**D5. HRCloud3 v1.1.3's seven decisions**, to confirm or reverse, & its design freeze. They're listed in its status notes. The seventh is rule 6's reading for an Engine file's stamp ([NCR-0019][NCR-0019] item 3). The re-inspection passed & left both the seventh & the freeze to the chair. Best settled before the push, since a restamp would need inspecting again.

**D6. HRProtect's open decisions:** 13 from v0.0.9 & 11 from v0.0.8, none answered in its records since 12/05. Best settled before its canon sync, so a Fable session doesn't spend quota waiting on them.

**D7. A pointer to Town_Hall from Purple_Team's AGENTS.md & SOP-004**

- A successor who starts at AGENTS.md finds Purple_Team's records, but not the chair's plan or the journal of how it got there.
- The Clerk recommends one line in each, marked non-binding. If the chair agrees, it's the Purple Team's change to write.

**D8. RAR: licence it, or stop writing it** ([WO-0006][WO-0006]). Due before 2028-01-01. The Purple Team recommends stopping.

**D9. Decisions waiting in meeting notes**

- [MN-0001][MN-0001]: #7, release-candidate branches & convention 15; #8, a schedule for the read-only brief, which the Clerk could run; #9, naming the account successor.
- [MN-0002][MN-0002]: #4, ASP-0006's safe-open block; #5, the dissimilar-twin rule; #6, the peer review proposals. One of them is a continuity test: a fresh model, given only the public repositories, is told to carry development on. It would test the claim this org is built on. **Deferred by the chair on 12/10 as too soon:** he hasn't yet seen what operating the quality policy himself looks like.

**D11. What follows the two inspections**

The chair's candidates, 12/11:

1. **HRConvert2: rework the Model pipelines.** Replace MeshLab & PyMeshLab ([WO-0007][WO-0007]), & approve xorriso, meshlab2 & Blender, in several bites for one release.
2. **HRProtect: its first UI**, from a spec canon generates. Fable work, so costly, but HRProtect's work has given some of the cleanest Engine code & tests, so its collateral benefit is the greatest.
3. **HRCloud3: compression & storage, toward app development & pipeline integration.** The most product progress per token.

- The Clerk recommends each product's canon sync first, as its own release, so the renewals reach users before 01/01 (D3). Then 1, the only candidate with a clock: from 01/01 the current Model pipeline warns on every request, & is refused where current approvals are required, until WO-0007 ships. Then 3, whose queue is already v1.1.4 & then Step 7. Then 2, when Fable quota is plentiful.
- For 1: each new dependency needs an audit & the Owner's approval before the release that ships it, so the dependency chat can audit while the syncs run. Settle first whether meshlab2 counts as MeshLab under WO-0007, & whether it has a Linux release yet. xorriso is [WO-0004][WO-0004], Canon's, for the Archive pipeline & due before 2028-01-01, so it can ride along or wait. Blender is a big new parser of untrusted files, so expect the heaviest audit of the three.
- For 2: SOP-004's canon-lag rule points at HRProtect, but at its sync from v5.1.0, not its UI. Canon's display plan puts the Engine's surfaces & a client-shell spike before any app adopts a UI, & no spike had run at its last revision. D6 comes first too.
- Blocks: nothing now. Both inspections passed.

**D12. HRConvert2 v4.4.5's open calls**, from its status notes

- Whether HRConvert2's changed copies of Engine documents take `ur` ([NCR-0020][NCR-0020] item 5).
- Whether the fault list's version becomes a placeholder the planter fills, which ends an edit each release & changes T-HRCONVERT2-013.
- Whether the 47 never-audited dependencies get a fifth batch now, so `-v` stops showing NOT YET AUDITED before the Q1 triage. Nothing lapses meanwhile.

**D10. Approving the quality system**

- The Quality Manual, SOP-001 to SOP-007 & WI-001 to WI-003 are all DRAFT, so they're guidance until the Owner approves them. [R-002][risk] asks for SOP-001 & SOP-002 first.
- The procedure corrections in [NCR-0013][NCR-0013], [NCR-0015][NCR-0015] & [NCR-0016][NCR-0016] each wait on the Owner's approval as well.

## The chair's own to-dos

- [x] [NCR-0006][NCR-0006], Major: replace the convention list in the claude.ai Project instructions with a pointer to canon's `Documentation/CODING_CONVENTIONS.txt`. Done 12/10, & the Clerk checked it. The Purple Team closes the NCR once its document register lists the instructions as a controlled copy.
- [x] Send HRConvert2 v4.4.4 & HRCloud3 v1.1.3 to release inspection under [WI-003][WI-003]. Both passed, HRCloud3's on re-inspection after [HOLD-0003][HOLD-0003].
- [x] Push & tag HRConvert2 v4.4.4. Done 12/11.
- [ ] Push & tag HRConvert2 v4.4.5, then give the product chat its commit for [Purple_Team #44][PT44].
- [ ] Push HRCloud3 v1.1.3, then give the product chat its commit for [#38][PT38].
- [ ] Run HRConvert2's egress test on the dev machine, to close [NCR-0011][NCR-0011].

## The short straw, as the Clerk reads it

By [SOP-004][SOP-004]. The chair rules.

- **The limit on work in progress.** HRConvert2 v4.4.5 & HRCloud3 v1.1.3 have passed inspection, so under SOP-004's limit of one uninspected version per product, each product's next build may start.
- **1. Urgent.** No Critical NCR is open, & anything under embargo is the chair's to weigh privately. Two open bugs reached users: [NCR-0004][NCR-0004], Major, whose fix is [WO-0002][WO-0002], a Small job for Canon; & [NCR-0018][NCR-0018], Minor, in HRConvert2's documents. Beyond those, the pressure is the date, 2027-01-01.
- **2. Canon lag.** HRProtect carries canon v5.1.0, four versions behind, & HRCloud3 v5.1.1. HRConvert2 reaches v5.1.4 with v4.4.5.
- **3. Neglect.** HRProtect again: its last status notes are from 12/05.

So: the two pushes, then HRCloud3's v1.1.4 for the deadline, & WO-0002 when Canon has a Small job's quota. HRProtect is the short straw on lag & neglect, but its sync spends Fable quota ([WI-002][WI-002]).

## Work by quota

From Purple_Team's [work orders][WO] & open NCRs, sized for the quota in hand.

- **Large:** [WO-0007][WO-0007], the Model pipeline without MeshLab, in progress. Canon's reconciliation of the products' `ur` changes.
- **Medium:** [WO-0001][WO-0001], a check for convention 22. [WO-0004][WO-0004], xorriso in place of Genisoimage & Syslinux Utils.
- **Small:** [WO-0002][WO-0002], which closes [NCR-0004][NCR-0004]. [WO-0005][WO-0005], 7-Zip proper. [WO-0008][WO-0008], one clock for approvals, Small to Medium. Canon's corrections for [NCR-0009][NCR-0009], [NCR-0012][NCR-0012] & [NCR-0014][NCR-0014]. HRConvert2's for [NCR-0018][NCR-0018].

## Blocked

- [WO-0006][WO-0006] waits on the chair (D8).
- [NCR-0011][NCR-0011] waits on the egress test on a real host.

## Calendar

- **From about 12/17:** canon v5.1.4 may be tagged (D3).
- **By 12/31:** HRCloud3's v1.1.4 & HRProtect's sync pushed, so their users have the renewals.
- **2027-01-01:** 2026's dependency approvals lapse wherever they haven't been renewed, MeshLab & PyMeshLab everywhere, & so does every tool calibration given in 2026 (D4).
- **Q1 2027:** triage the 43 dependencies never audited, parsers of untrusted input first, as [WO-0003][WO-0003] lays out.
- **Before 2028-01-01:** [WO-0004][WO-0004], [WO-0005][WO-0005] & [WO-0006][WO-0006].
- **Every two weeks or so:** the planning document, & a quality pass from each product that reads one component by hand ([SOP-006][SOP-006]). No management review is recorded yet, so the next planning document makes MR-0001.
- **Each release:** the three documents, the chair's approval line, inspection under WI-003, & the chair's own test before pushing.

## For the Purple Team

Drift the Clerk noticed in Purple_Team's records. The chair routes it, or doesn't.

- [WO-0003][WO-0003] still reads READY, in its file & in the index, though v5.1.4 carried batches A to D & passed re-inspection, & HRConvert2 v4.4.5 has taken them.
- [CAPA-0003][CAPA-0003] reads "VERIFIED, waiting on NCR-0003", & NCR-0003 closed on 2026-12-08.
- R-010 in the [risk register][risk] says NCR-0005 is open. It closed on 2026-12-07.
- [MN-0001][MN-0001]'s action 10 is still Open, though NCR-0001's advisory was published on 2026-12-09.
- The [hand inspection register][hand] holds no pass from this cycle, only the two rows rebuilt from before it.

[risk]: https://github.com/zelon88/Purple_Team/blob/HEAD/REGISTERS/RISK_REGISTER.md
[hand]: https://github.com/zelon88/Purple_Team/blob/HEAD/REGISTERS/HAND_INSPECTION.md
[WO]: https://github.com/zelon88/Purple_Team/tree/HEAD/WORK_ORDERS
[WO-0001]: https://github.com/zelon88/Purple_Team/blob/HEAD/WORK_ORDERS/WO-0001_CONVENTION_22_CHECK.md
[WO-0002]: https://github.com/zelon88/Purple_Team/blob/HEAD/WORK_ORDERS/WO-0002_EDGE_UPDATE_BRANCH.md
[WO-0003]: https://github.com/zelon88/Purple_Team/blob/HEAD/WORK_ORDERS/WO-0003_APPROVAL_RENEWAL_2027.md
[WO-0004]: https://github.com/zelon88/Purple_Team/blob/HEAD/WORK_ORDERS/WO-0004_REPLACE_GENISOIMAGE_SYSLINUX.md
[WO-0005]: https://github.com/zelon88/Purple_Team/blob/HEAD/WORK_ORDERS/WO-0005_REPLACE_P7ZIP.md
[WO-0006]: https://github.com/zelon88/Purple_Team/blob/HEAD/WORK_ORDERS/WO-0006_RAR_DECISION.md
[WO-0007]: https://github.com/zelon88/Purple_Team/blob/HEAD/WORK_ORDERS/WO-0007_MODEL_PIPELINE_WITHOUT_MESHLAB.md
[WO-0008]: https://github.com/zelon88/Purple_Team/blob/HEAD/WORK_ORDERS/WO-0008_APPROVAL_EXPIRY_AND_TIME.md
[NCR-0004]: https://github.com/zelon88/Purple_Team/blob/HEAD/RECORDS/NCR/NCR-0004.md
[NCR-0006]: https://github.com/zelon88/Purple_Team/blob/HEAD/RECORDS/NCR/NCR-0006.md
[NCR-0009]: https://github.com/zelon88/Purple_Team/blob/HEAD/RECORDS/NCR/NCR-0009.md
[NCR-0011]: https://github.com/zelon88/Purple_Team/blob/HEAD/RECORDS/NCR/NCR-0011.md
[NCR-0012]: https://github.com/zelon88/Purple_Team/blob/HEAD/RECORDS/NCR/NCR-0012.md
[NCR-0013]: https://github.com/zelon88/Purple_Team/blob/HEAD/RECORDS/NCR/NCR-0013.md
[NCR-0014]: https://github.com/zelon88/Purple_Team/blob/HEAD/RECORDS/NCR/NCR-0014.md
[NCR-0015]: https://github.com/zelon88/Purple_Team/blob/HEAD/RECORDS/NCR/NCR-0015.md
[NCR-0016]: https://github.com/zelon88/Purple_Team/blob/HEAD/RECORDS/NCR/NCR-0016.md
[NCR-0017]: https://github.com/zelon88/Purple_Team/blob/HEAD/RECORDS/NCR/NCR-0017.md
[NCR-0018]: https://github.com/zelon88/Purple_Team/blob/HEAD/RECORDS/NCR/NCR-0018.md
[CAPA-0003]: https://github.com/zelon88/Purple_Team/blob/HEAD/RECORDS/CAPA/CAPA-0003.md
[MN-0001]: https://github.com/zelon88/Purple_Team/blob/HEAD/MEETINGS/MN-0001.md
[MN-0002]: https://github.com/zelon88/Purple_Team/blob/HEAD/MEETINGS/MN-0002.md
[SOP-004]: https://github.com/zelon88/Purple_Team/blob/HEAD/SOP/SOP-004_ORCHESTRATION.md
[SOP-005]: https://github.com/zelon88/Purple_Team/blob/HEAD/SOP/SOP-005_RELEASE.md
[SOP-006]: https://github.com/zelon88/Purple_Team/blob/HEAD/SOP/SOP-006_PLANNING_AND_QUALITY_CYCLE.md
[SOP-007]: https://github.com/zelon88/Purple_Team/blob/HEAD/SOP/SOP-007_TEST_AND_TOOL_REGISTRATION.md
[WI-002]: https://github.com/zelon88/Purple_Team/blob/HEAD/WI/WI-002_QUALIFIED_MODELS.md
[WI-003]: https://github.com/zelon88/Purple_Team/blob/HEAD/WI/WI-003_RELEASE_INSPECTION.md
[PT38]: https://github.com/zelon88/Purple_Team/pull/38
[PT44]: https://github.com/zelon88/Purple_Team/pull/44
[NCR-0020]: https://github.com/zelon88/Purple_Team/blob/HEAD/RECORDS/NCR/NCR-0020.md
[HOLD-0003]: https://github.com/zelon88/Purple_Team/blob/HEAD/RECORDS/HOLDS/HOLD-0003.md
[NCR-0019]: https://github.com/zelon88/Purple_Team/blob/HEAD/RECORDS/NCR/NCR-0019.md
