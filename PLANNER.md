# Planner

Non-binding. Kept by the Clerk, & the chair may strike anything.

Last swept 2026-12-12, from Purple_Team at `a63ae93`, each product's default branch & tags, & the latest status notes. Purple_Team's records are linked here, not restated.

## Where things stand

| Product | Default branch | Newest tag | Canon it carries | Next |
| :--- | :--- | :--- | :--- | :--- |
| HRProprietary | v5.1.4, pushed 12/10 | v5.1.1 | Is canon | Tag v5.1.4 (D3). Reconcile the products' `ur` changes, among them HRConvert2's UNAPPROVED folder & v4.4.7, & HRCloud3's apps. |
| HRConvert2 | v4.4.6 | v4.4.6 | v5.1.4 | v4.4.7, a patch, in final inspection (D16). Then meshlab2 & Blender, built into UNAPPROVED until each is approved (D12). |
| HRCloud3 | v1.1.4 | None | v5.1.4 | Compression & encryption nearly done, & the admin, settings & app pages work. No pipelines yet. |
| HRProtect | v0.0.9 | None | v5.1.0 | Canon sync on Fable next week, with full quota (D13), after its open decisions (D6). |
| ScanCore | Not read | v2.0.0 | n/a | No status notes in the Project, so the Clerk can't see its state. |

## The 2027-01-01 deadline

Every dependency approval given in 2026 lapses on 2027-01-01 ([R-001][risk]). Canon v5.1.4 carries the renewals, [WO-0003][WO-0003]'s batches A to D. WO-0003 is done when the products have taken them & R-001 is closed.

- **Done for HRConvert2 & HRCloud3.** HRConvert2 v4.4.6 is tagged & carries them, so its users on `'latest'` have them. v4.4.5, the sync itself, was never tagged, & stays untagged: a GitHub release for it now would become `'latest'` & move installations back ([NCR-0023][NCR-0023] item 2). HRCloud3 v1.1.4 is pushed & carries them, & HRCloud3 has no tags.
- **HRProprietary.** v5.1.4 carries them. No installation updates from canon's own tags ([REL-HRProprietary-v5.1.4][REL514], step 8), so its tag (D3) changes no installation's approvals.
- **HRProtect** is the last product still on 2026's approvals. It has no tags, & `--Require Current Dependency Approvals--` ships FALSE, so on 01/01 its pipelines warn rather than stop. Its sync from canon v5.1.0 is next week's work on Fable, with full quota (D13).
- **MeshLab & PyMeshLab** weren't renewed. HRConvert2 v4.4.6 retired both & runs its Model pipeline on Assimp & trimesh. [WO-0007][WO-0007] is still in progress.
- **Tool calibrations** lapse on 01/01 too, under [SOP-007][SOP-007] (D4).
- [WO-0008][WO-0008] gives approvals one expiry rule & one clock, so every reader lapses an approval at the same moment ([NCR-0017][NCR-0017]).

## Docket

Decisions awaiting the chair, the most pressing first. The Clerk recommends & the chair rules. D1 & D2 were ruled on 2026-12-10; D2's direct commits come back here once the format settles.

**D16. HRConvert2 v4.4.7, in final inspection**

- Whether it's tagged, & when. The inspection prompt asks, & the release pull request's Tag section records it before the merge.
- [Purple_Team #60][PT60], its tool register entries, is open for the chair's merge.

**D3. Tagging canon v5.1.4**

- From about 12/17, after a week on `main`, or sooner if the chair shortens the week. HRConvert2's half of D3 was settled when v4.4.6 was tagged.
- The Purple Team's view ([MN-0005][MN-0005]): v5.1.4 changes approval records & no code, & its Inspector tested the upgrade from the v5.1.1 tag. SOP-005's week guards against a code defect found in the field. Shortening it is the chair's call, recorded before the tag. No installation updates from canon's own tags ([REL-HRProprietary-v5.1.4][REL514], step 8), so the date changes no installation's approvals either way.
- Since 12/12, `main` carries the release gate's workflow on top of v5.1.4, so the inspected commit, `5c3eb01`, is no longer its tip. Which commit the tag names is worth settling with the Purple Team.

**D6. HRProtect's open decisions:** 13 from v0.0.9 & 11 from v0.0.8, none answered in its records since 12/05. Best settled before next week's canon sync, so the Fable session doesn't spend quota waiting on them.

**D4. Tool calibrations given in December**

- Every calibration lapses on the January 1st after it was given ([SOP-007][SOP-007]), & every one on the registers was given on 12/10 or 12/11, as [NCR-0013][NCR-0013] item 4 points out.
- The Purple Team proposes MN-0003's December rule for calibrations too: one given on or after December 1st expires on January 1st of the year after next ([MN-0005][MN-0005]). No ruling yet.
- Blocks: registered evidence for January's releases.

**D12. HRConvert2's open calls**, from its v4.4.5 to v4.4.7 status notes & its Model pipeline plan

- Whether meshlab2 counts as MeshLab under MN-0003, which didn't renew MeshLab. It is MeshLab's own team's rewrite, its app is named MeshLab, & its Python module is pymeshlab2. meshlab2 & Blender wait until v4.4.7 is pushed, by the chair's word of 12/12, so this is best answered before then.
- Whether xorriso goes into HRConvert2 as `ur` now, or waits for canon's [WO-0004][WO-0004].
- Whether HRConvert2's changed copies of Engine documents take `ur` ([NCR-0020][NCR-0020] item 5).
- Whether the fault list's version becomes a placeholder the planter fills, which ends an edit each release & changes T-HRCONVERT2-013.
- Whether the rest of the never-audited dependencies get a fifth batch before the Q1 triage. Grep stays unaudited until then, by the chair's word of 12/11.

**D8. RAR: licence it, or stop writing it** ([WO-0006][WO-0006]). Due before 2028-01-01.

- The Purple Team's view changed on 12/12 ([MN-0005][MN-0005]), after reading HRConvert2's manifest. RAR is never installed or bundled, because its licence forbids redistribution, so an administrator installs it by hand & the licence is between that administrator & RARLAB. HonestRepair spends nothing.
- So it now recommends option 2, keeping RAR, as long as the documentation tells an administrator that RAR is commercial & needs a licence after RARLAB's trial. No ruling yet.

**D9. [MN-0001][MN-0001]'s #8, a schedule for the read-only brief.** Open again: the chair withdrew the line closing it before the Purple Team recorded his rulings ([MN-0005][MN-0005] item 3).

**D15. The Owner's three in [MN-0002][MN-0002]**, moved here from D9

- #4, ASP-0006's safe-open block; #5, the dissimilar-twin rule; #6, the peer review proposals. One of them is a continuity test: a fresh model, given only the public repositories, is told to carry development on. It would test the claim this org is built on.
- **Deferred by the chair on 12/10 as too soon:** he hasn't yet seen what operating the quality policy himself looks like.

### Settled

- **D14, done 12/12,** for [NCR-0023][NCR-0023]: the chair merged the release gate's workflow in HRProprietary #23, HRConvert2 #184, HRCloud3 #17 & HRProtect #8, & reports his comment on HRConvert2 #183 posted. ScanCore has none. NCR-0023 closes once the Purple Team finds the gate required to merge, a branch protection setting the Clerk can't read.
- **D13, ruled 12/12:** option 1, with full focus on HRCloud3. HRProtect next week, with full quota. **Redirected by the chair the same day:** the week went to HRConvert2 v4.4.7 instead.
- **D7, ruled 12/12 & done:** AGENTS.md & SOP-004 point to Town_Hall, non-binding ([MN-0005][MN-0005]).
- **D9's #7 & #9, ruled 12/12** & recorded in [MN-0005][MN-0005]: no release-candidate branches, so releases stay drop-in archives under SOP-005, & #9 done, as [MN-0004][MN-0004] records. #8 is open again, as D9 above. MN-0002's three, which D9 also held, are D15.
- **D10, settled 12/11** in [MN-0004][MN-0004], before the Clerk's sweep caught it. QM-001, SOP-002, SOP-003, SOP-005 & WI-001 to WI-003 are EFFECTIVE, & a change to the quality policy now takes both the Owner's & the Quality Manager's keys. SOP-001, SOP-004 & SOP-006 stay DRAFT for work of their own, & SOP-007 for [NCR-0019][NCR-0019]'s corrections. The corrections in [NCR-0013][NCR-0013], [NCR-0015][NCR-0015] & [NCR-0016][NCR-0016] come to the chair as the Purple Team writes them.
- **D5 & D11** were overtaken by events on 12/12. See the journal.

## The chair's own to-dos

- [x] [NCR-0006][NCR-0006], Major: replace the convention list in the claude.ai Project instructions with a pointer to canon's `Documentation/CODING_CONVENTIONS.txt`. Done 12/10, & the Clerk checked it. The Purple Team closed it on 12/12.
- [x] Release HRConvert2 v4.4.4 to v4.4.6, tagging v4.4.4 & v4.4.6, & HRCloud3 v1.1.3 & v1.1.4. Each passed inspection under [WI-003][WI-003].
- [x] Comment on HRConvert2 #183 with v4.4.6's acceptance & tag decision, in the chair's own words ([NCR-0023][NCR-0023] item 1). Posted 12/12, by the chair's report.
- [ ] Push HRConvert2 v4.4.7 with its repository `config.php`, sent as `REPOSITORY-ONLY-Resources-config.php`, committed as `Resources/config.php`. The archive leaves it out, & this is the first release since v4.4.4 whose repository `config.php` changes.
- [ ] After each push, give the product chat its commit, so its tool register pull request can name it.
- [ ] Run HRConvert2's egress test on the dev machine, to close [NCR-0011][NCR-0011].

## The short straw, as the Clerk reads it

By [SOP-004][SOP-004]. The chair rules.

- **The limit on work in progress.** HRConvert2 v4.4.7 is built & in final inspection, so HRConvert2 starts no new build until it's released. The others may start theirs.
- **1. Urgent.** No Critical NCR is open, & anything under embargo is the chair's to weigh privately. Two open bugs reached users. [NCR-0004][NCR-0004], Major, is fixed in canon v5.1.2, & HRConvert2 & HRCloud3 have taken the fix. It closes when HRProtect syncs. [NCR-0018][NCR-0018], Minor, is in HRConvert2's documents.
- **2. Canon lag.** HRProtect carries canon v5.1.0, four versions behind.
- **3. Neglect.** HRProtect again: its last status notes are from 12/05.

So: HRProtect's sync, on Fable, inspection included ([WI-002][WI-002]). Ruled for next week, with full quota (D13).

## Work by quota

From Purple_Team's [work orders][WO] & open NCRs, sized for the quota in hand.

- **Large:** HRProtect's canon sync, on Fable. Canon's reconciliation of the products' `ur` changes, which grows with each release. [WO-0007][WO-0007], in progress.
- **Medium:** [WO-0001][WO-0001], a check for convention 22. [WO-0004][WO-0004], xorriso in place of Genisoimage & Syslinux Utils (D12).
- **Small:** [WO-0005][WO-0005], 7-Zip proper. [WO-0008][WO-0008], one clock for approvals, Small to Medium. Canon's corrections for [NCR-0009][NCR-0009], [NCR-0012][NCR-0012] & [NCR-0014][NCR-0014]. HRConvert2's for [NCR-0018][NCR-0018].

## Blocked

- [NCR-0004][NCR-0004] waits on HRProtect's sync.
- [WO-0006][WO-0006] waits on the chair (D8).
- [NCR-0011][NCR-0011] waits on the egress test on a real host.
- [NCR-0023][NCR-0023] waits on the Purple Team's check of the chair's comment & of branch protection (D14).

## Calendar

- **From about 12/17:** canon v5.1.4 may be tagged (D3).
- **This week:** HRConvert2 v4.4.7's inspection & push (D16), in place of HRCloud3's round (D13, redirected).
- **Next week, after the weekly reset:** HRProtect's canon sync, with full quota (D13). D6 before it.
- **By 12/31:** HRProtect's sync pushed, so its users have the renewals.
- **2027-01-01:** 2026's dependency approvals lapse wherever they haven't been renewed, & so does every tool calibration given in 2026 (D4).
- **Q1 2027:** triage the never-audited dependencies, parsers of untrusted input first, as [WO-0003][WO-0003] lays out.
- **Before 2028-01-01:** [WO-0004][WO-0004], [WO-0005][WO-0005] & [WO-0006][WO-0006].
- **Every two weeks or so:** the planning document, & a quality pass from each product that reads one component by hand ([SOP-006][SOP-006]). No management review is recorded yet, so the next planning document makes MR-0001.
- **Each release:** the three documents, the chair's approval line, inspection under WI-003, & the chair's own test before pushing. Before merging, the release pull request's Owner acceptance, in the chair's own words, & its Tag section, which the release gate now checks ([NCR-0023][NCR-0023]).

## For the Purple Team

Drift the Clerk noticed in Purple_Team's records. The chair routes it, or doesn't.

- Nothing outstanding. [MN-0005][MN-0005] corrected all six items listed here on 12/12.

[risk]: https://github.com/zelon88/Purple_Team/blob/HEAD/REGISTERS/RISK_REGISTER.md
[WO]: https://github.com/zelon88/Purple_Team/tree/HEAD/WORK_ORDERS
[WO-0001]: https://github.com/zelon88/Purple_Team/blob/HEAD/WORK_ORDERS/WO-0001_CONVENTION_22_CHECK.md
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
[NCR-0019]: https://github.com/zelon88/Purple_Team/blob/HEAD/RECORDS/NCR/NCR-0019.md
[NCR-0020]: https://github.com/zelon88/Purple_Team/blob/HEAD/RECORDS/NCR/NCR-0020.md
[NCR-0023]: https://github.com/zelon88/Purple_Team/blob/HEAD/RECORDS/NCR/NCR-0023.md
[REL514]: https://github.com/zelon88/Purple_Team/blob/HEAD/RECORDS/RELEASES/REL-HRProprietary-v5.1.4.md
[MN-0001]: https://github.com/zelon88/Purple_Team/blob/HEAD/MEETINGS/MN-0001.md
[MN-0002]: https://github.com/zelon88/Purple_Team/blob/HEAD/MEETINGS/MN-0002.md
[MN-0004]: https://github.com/zelon88/Purple_Team/blob/HEAD/MEETINGS/MN-0004.md
[MN-0005]: https://github.com/zelon88/Purple_Team/blob/HEAD/MEETINGS/MN-0005.md
[PT60]: https://github.com/zelon88/Purple_Team/pull/60
[SOP-004]: https://github.com/zelon88/Purple_Team/blob/HEAD/SOP/SOP-004_ORCHESTRATION.md
[SOP-006]: https://github.com/zelon88/Purple_Team/blob/HEAD/SOP/SOP-006_PLANNING_AND_QUALITY_CYCLE.md
[SOP-007]: https://github.com/zelon88/Purple_Team/blob/HEAD/SOP/SOP-007_TEST_AND_TOOL_REGISTRATION.md
[WI-002]: https://github.com/zelon88/Purple_Team/blob/HEAD/WI/WI-002_QUALIFIED_MODELS.md
[WI-003]: https://github.com/zelon88/Purple_Team/blob/HEAD/WI/WI-003_RELEASE_INSPECTION.md
