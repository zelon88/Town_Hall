# Planner

Non-binding. Kept by the Clerk, & the chair may strike anything.

Last swept 2026-12-12, from Purple_Team at `7031050`, each product's default branch & tags, & the latest status notes. Purple_Team's records are linked here, not restated.

## Where things stand

| Product | Default branch | Newest tag | Canon it carries | Next |
| :--- | :--- | :--- | :--- | :--- |
| HRProprietary | v5.1.4, pushed 12/10 | v5.1.1 | Is canon | Tag v5.1.4 (D3). Reconcile the products' `ur` changes, among them HRConvert2's UNAPPROVED folder & HRCloud3's apps. |
| HRConvert2 | v4.4.6 | v4.4.6 | v5.1.4 | v4.4.7: meshlab2 & Blender, built into UNAPPROVED until each is approved (D12). |
| HRCloud3 | v1.1.4 | None | v5.1.4 | Compression & encryption nearly done, & the admin, settings & app pages work. No pipelines yet. |
| HRProtect | v0.0.9 | None | v5.1.0 | Canon sync on Fable, after its open decisions (D6). |
| ScanCore | Not read | v2.0.0 | n/a | No status notes in the Project, so the Clerk can't see its state. |

## The 2027-01-01 deadline

Every dependency approval given in 2026 lapses on 2027-01-01 ([R-001][risk]). Canon v5.1.4 carries the renewals, [WO-0003][WO-0003]'s batches A to D. WO-0003 is done when the products have taken them & R-001 is closed.

- **Done for HRConvert2 & HRCloud3.** HRConvert2 v4.4.6 is tagged & carries them, so its users on `'latest'` have them. v4.4.5, the sync itself, was never tagged. HRCloud3 v1.1.4 is pushed & carries them, & HRCloud3 has no tags.
- **HRProprietary.** Its users on `'latest'` get them when v5.1.4 is tagged (D3).
- **HRProtect** is the last product still on 2026's approvals. It has no tags, & `--Require Current Dependency Approvals--` ships FALSE, so on 01/01 its pipelines warn rather than stop. Its sync is a Fable bite from canon v5.1.0 (D13).
- **MeshLab & PyMeshLab** weren't renewed. HRConvert2 v4.4.6 retired both & runs its Model pipeline on Assimp & trimesh. [WO-0007][WO-0007] is still in progress.
- **Tool calibrations** lapse on 01/01 too, under [SOP-007][SOP-007] (D4).
- [WO-0008][WO-0008] gives approvals one expiry rule & one clock, so every reader lapses an approval at the same moment ([NCR-0017][NCR-0017]).

## Docket

Decisions awaiting the chair, the most pressing first. The Clerk recommends & the chair rules. D1 & D2 were ruled on 2026-12-10; D2's direct commits come back here once the format settles.

**D13. The rest of this week's quota, about 25%**

- Option 1: one more round each for HRConvert2 & HRCloud3, then release both.
- Option 2: one more round for HRProtect, which the chair expects to run out of quota in final inspection.
- The Clerk recommends option 1, HRCloud3's round first. [SOP-004][SOP-004] & AGENTS.md say never to start a job bigger than the quota in hand. HRCloud3's testing is cheapest now, before pipelines, & it gives the most progress per token. Then HRProtect's sync as the first job after the weekly reset: it is the short straw on every count below, & the last product without the renewals.
- If HRConvert2's round has to shrink, meshlab2 is the part to cut, since its question in D12 is still open.

**D3. How the renewals reach `'latest'` before 2027-01-01**

- **HRConvert2's half is settled:** v4.4.6 is tagged & carries them.
- Canon's half remains: tag v5.1.4 from about 12/17, after a week on `main` & a tested upgrade from tag v5.1.1, or sooner if the chair lets the renewals skip the week, as a security fix does.
- The Clerk recommends keeping the week for canon. Nothing is gained by hurrying.

**D6. HRProtect's open decisions:** 13 from v0.0.9 & 11 from v0.0.8, none answered in its records since 12/05. Best settled before its canon sync, so a Fable session doesn't spend quota waiting on them.

**D12. HRConvert2's open calls**, from its v4.4.5 & v4.4.6 status notes & its Model pipeline plan

- Whether meshlab2 counts as MeshLab under MN-0003, which didn't renew MeshLab. It is MeshLab's own team's rewrite, its app is named MeshLab, & its Python module is pymeshlab2. Best answered before v4.4.7 builds it.
- Whether xorriso goes into HRConvert2 as `ur` now, or waits for canon's [WO-0004][WO-0004].
- Whether HRConvert2's changed copies of Engine documents take `ur` ([NCR-0020][NCR-0020] item 5).
- Whether the fault list's version becomes a placeholder the planter fills, which ends an edit each release & changes T-HRCONVERT2-013.
- Whether the rest of the never-audited dependencies get a fifth batch before the Q1 triage. Grep stays unaudited until then, by the chair's word of 12/11.

**D4. Tool calibrations given in December**

- Every calibration lapses on the January 1st after it was given ([SOP-007][SOP-007]), the 29 canon tools calibrated on 12/10 among them. [NCR-0013][NCR-0013] item 4 suggests letting a late-year calibration run to the January 1st after next, as the December rule does for approvals.
- Blocks: registered evidence for January's releases.
- **Deferred by the chair on 12/10:** the tool calibration can wait.

**D7. A pointer to Town_Hall from Purple_Team's AGENTS.md & SOP-004**

- A successor who starts at AGENTS.md finds Purple_Team's records, but not the chair's plan or the journal of how it got there.
- The Clerk recommends one line in each, marked non-binding. If the chair agrees, it's the Purple Team's change to write.

**D8. RAR: licence it, or stop writing it** ([WO-0006][WO-0006]). Due before 2028-01-01. The Purple Team recommends stopping.

**D9. Decisions waiting in meeting notes**

- [MN-0001][MN-0001]: #7, release-candidate branches & convention 15; #8, a schedule for the read-only brief, which the Clerk could run; #9, naming the account successor.
- [MN-0002][MN-0002]: #4, ASP-0006's safe-open block; #5, the dissimilar-twin rule; #6, the peer review proposals. One of them is a continuity test: a fresh model, given only the public repositories, is told to carry development on. It would test the claim this org is built on. **Deferred by the chair on 12/10 as too soon:** he hasn't yet seen what operating the quality policy himself looks like.

**D10. Approving the quality system**

- The Quality Manual, SOP-001 to SOP-007 & WI-001 to WI-003 are all DRAFT, so they're guidance until the Owner approves them. [R-002][risk] asks for SOP-001 & SOP-002 first.
- The procedure corrections in [NCR-0013][NCR-0013], [NCR-0015][NCR-0015] & [NCR-0016][NCR-0016] each wait on the Owner's approval as well.

D5 & D11 were overtaken by events: HRCloud3 shipped v1.1.3 & v1.1.4, with rule 6's reading ruled & v1.1.4's freeze recorded, & HRConvert2 retired MeshLab & PyMeshLab in v4.4.6. See the journal for 12/12.

## The chair's own to-dos

- [x] [NCR-0006][NCR-0006], Major: replace the convention list in the claude.ai Project instructions with a pointer to canon's `Documentation/CODING_CONVENTIONS.txt`. Done 12/10, & the Clerk checked it.
- [x] Release HRConvert2 v4.4.4 to v4.4.6, tagging v4.4.4 & v4.4.6, & HRCloud3 v1.1.3 & v1.1.4. Each passed inspection under [WI-003][WI-003].
- [ ] After each push, give the product chat its commit, so its tool register pull request can name it.
- [ ] Run HRConvert2's egress test on the dev machine, to close [NCR-0011][NCR-0011].

## The short straw, as the Clerk reads it

By [SOP-004][SOP-004]. The chair rules.

- **The limit on work in progress.** No product has a built, uninspected version, so each may start its next build.
- **1. Urgent.** No Critical NCR is open, & anything under embargo is the chair's to weigh privately. Two open bugs reached users. [NCR-0004][NCR-0004], Major, is fixed in canon v5.1.2, & HRConvert2 & HRCloud3 have taken the fix. It closes when HRProtect syncs. [NCR-0018][NCR-0018], Minor, is in HRConvert2's documents.
- **2. Canon lag.** HRProtect carries canon v5.1.0, four versions behind.
- **3. Neglect.** HRProtect again: its last status notes are from 12/05.

So: HRProtect's sync, as soon as there is Fable quota to finish it, inspection included ([WI-002][WI-002]). See D13.

## Work by quota

From Purple_Team's [work orders][WO] & open NCRs, sized for the quota in hand.

- **Large:** HRProtect's canon sync, on Fable. Canon's reconciliation of the products' `ur` changes, which grows with each release. [WO-0007][WO-0007], in progress.
- **Medium:** [WO-0001][WO-0001], a check for convention 22. [WO-0004][WO-0004], xorriso in place of Genisoimage & Syslinux Utils (D12).
- **Small:** [WO-0005][WO-0005], 7-Zip proper. [WO-0008][WO-0008], one clock for approvals, Small to Medium. Canon's corrections for [NCR-0009][NCR-0009], [NCR-0012][NCR-0012] & [NCR-0014][NCR-0014]. HRConvert2's for [NCR-0018][NCR-0018].

## Blocked

- [NCR-0004][NCR-0004] waits on HRProtect's sync.
- [WO-0006][WO-0006] waits on the chair (D8).
- [NCR-0011][NCR-0011] waits on the egress test on a real host.

## Calendar

- **From about 12/17:** canon v5.1.4 may be tagged (D3).
- **After the weekly reset:** HRProtect's sync, if the chair rules so (D13).
- **By 12/31:** HRProtect's sync pushed, so its users have the renewals.
- **2027-01-01:** 2026's dependency approvals lapse wherever they haven't been renewed, & so does every tool calibration given in 2026 (D4).
- **Q1 2027:** triage the never-audited dependencies, parsers of untrusted input first, as [WO-0003][WO-0003] lays out.
- **Before 2028-01-01:** [WO-0004][WO-0004], [WO-0005][WO-0005] & [WO-0006][WO-0006].
- **Every two weeks or so:** the planning document, & a quality pass from each product that reads one component by hand ([SOP-006][SOP-006]). No management review is recorded yet, so the next planning document makes MR-0001.
- **Each release:** the three documents, the chair's approval line, inspection under WI-003, & the chair's own test before pushing.

## For the Purple Team

Drift the Clerk noticed in Purple_Team's records. The chair routes it, or doesn't.

- [WO-0002][WO-0002] still reads READY, though canon v5.1.2 carries its fix & that release's inspection found it held. NCR-0004 now waits only on HRProtect's sync.
- [WO-0003][WO-0003] still reads READY, in its file & in the index, though v5.1.4 carried batches A to D, & HRConvert2 & HRCloud3 have taken them.
- [NCR-0006][NCR-0006] is still OPEN, though the Project instructions have pointed at canon since 12/10. Its closure waits on the document register.
- [CAPA-0003][CAPA-0003] reads "VERIFIED, waiting on NCR-0003", & NCR-0003 closed on 2026-12-08.
- R-010 in the [risk register][risk] says NCR-0005 is open. It closed on 2026-12-07.
- [MN-0001][MN-0001]'s action 10 is still Open. Its advisory was published on 2026-12-09, once v5.1.1 & v4.4.3 carried the fix, as NCR-0001 records. v5.1.2, which the action also names, was never tagged, & canon's next tag is v5.1.4 (D3).

[risk]: https://github.com/zelon88/Purple_Team/blob/HEAD/REGISTERS/RISK_REGISTER.md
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
[NCR-0020]: https://github.com/zelon88/Purple_Team/blob/HEAD/RECORDS/NCR/NCR-0020.md
[CAPA-0003]: https://github.com/zelon88/Purple_Team/blob/HEAD/RECORDS/CAPA/CAPA-0003.md
[MN-0001]: https://github.com/zelon88/Purple_Team/blob/HEAD/MEETINGS/MN-0001.md
[MN-0002]: https://github.com/zelon88/Purple_Team/blob/HEAD/MEETINGS/MN-0002.md
[SOP-004]: https://github.com/zelon88/Purple_Team/blob/HEAD/SOP/SOP-004_ORCHESTRATION.md
[SOP-006]: https://github.com/zelon88/Purple_Team/blob/HEAD/SOP/SOP-006_PLANNING_AND_QUALITY_CYCLE.md
[SOP-007]: https://github.com/zelon88/Purple_Team/blob/HEAD/SOP/SOP-007_TEST_AND_TOOL_REGISTRATION.md
[WI-002]: https://github.com/zelon88/Purple_Team/blob/HEAD/WI/WI-002_QUALIFIED_MODELS.md
[WI-003]: https://github.com/zelon88/Purple_Team/blob/HEAD/WI/WI-003_RELEASE_INSPECTION.md
