# Planner

Non-binding. Kept by the Clerk, & the chair may strike anything.

Last swept 2026-12-21, from Purple_Team at `02f1cc8`, each product's default branch & tags, & the latest status notes. Purple_Team's records are linked here, not restated.

## Where things stand

| Product | Default branch | Newest tag | Canon it carries | Next |
| :--- | :--- | :--- | :--- | :--- |
| HRProprietary | v5.1.5, pushed 12/18 | v5.1.5 | Is canon | v5.1.6, under way: [WO-0010][WO-0010], HRConvert2's gate programs for the Model pipeline, for [NCR-0033][NCR-0033]. Candidate 1 is halted for your design freeze. [WO-0011][WO-0011], Small, answers [NCR-0035][NCR-0035], Critical, & isn't in v5.1.6 yet. Then pipeline fallback behaviour & the real-time monitor TUI, then GUI applications. The TUI moved here from HRProtect by the chair's word of 12/19, & HRProtect takes it at its next sync, on Fable. The products' `ur` changes wait to be reconciled, among them HRConvert2's UNAPPROVED folder & HRCloud3's apps. |
| HRConvert2 | v4.4.8, pushed 12/19 as [HRConvert2 #188][HRC188] | v4.4.8 | v5.1.4 | v4.4.8 passed under [REL-HRConvert2-v4.4.8][REL448], after [HOLD-0005][HOLD-0005] & HOLD-0006. Then v4.4.9, which corrects the 3D Scenes install's NumPy, by HOLD-0005's concession. Canon v5.1.5's Authentication Core at its next sync. |
| HRCloud3 | v1.1.5, pushed 12/18 | None | v5.1.5 | Compression & encryption nearly done, & the admin, settings & app pages work. No pipelines yet. |
| HRProtect | v1.0.0, pushed 12/21 as HRProtect #9 | v1.0.0 | v5.1.5 | v1.0.0 passed under [REL-HRProtect-v1.0.0][RELHRP100]. Next, more security features, on Fable, by the chair's word of 12/19. The real-time monitor TUI went to canon. |
| ScanCore | Not read | v2.0.0 | n/a | No status notes in the Project. Since 12/08, only the release gate's workflow has landed. |

## The 2027-01-01 deadline

Every dependency approval given in 2026 lapses on 2027-01-01 ([R-001][risk]). Canon v5.1.4 carries the renewals, [WO-0003][WO-0003]'s batches A to D. WO-0003 is done when the products have taken them & R-001 is closed.

- **Done for HRConvert2 & HRCloud3.** HRConvert2 v4.4.6 & v4.4.7 are tagged & carry them, so its users on `'latest'` have them. v4.4.5, the sync itself, was never tagged, & stays untagged: a GitHub release for it now would become `'latest'` & move installations back ([NCR-0027][NCR-0027] item 2). HRCloud3 v1.1.4 is pushed & carries them, & HRCloud3 has no tags.
- **HRProprietary.** v5.1.4 & v5.1.5 carry them, & both are tagged. No installation updates from canon's own tags ([REL-HRProprietary-v5.1.4][REL514], step 8).
- **HRProtect** v1.0.0 was pushed & tagged on 12/21 & carries the renewals, so every product has them & [WO-0003][WO-0003] is DONE. R-001 stays open until [WO-0008][WO-0008].
- **Clearances** [CLR-0001][CLR1] & [CLR-0002][CLR2] now lapse on 2028-01-01, by [MN-0006][MN-0006], & need no renewal this season.
- **MeshLab & PyMeshLab** weren't renewed, & their approvals end on 01/01/2027. HRConvert2 v4.4.6 retired both & runs its Model pipeline on Assimp & trimesh. Canon still names both in its Model pipeline's record, so from 01/01 that pipeline warns on every request, & is refused where an administrator requires current approvals, until canon takes HRConvert2's Model work ([WO-0007][WO-0007]). WO-0007 asks for a one-sentence notice to administrators until then. The Clerk found none in canon on 12/20. HRCloud3 carries the same record but accepts no pipeline, as the QM found for NCR-0033 on 12/21.
- **Tool calibrations** now expire on 2028-01-01. By [MN-0006][MN-0006] & [SOP-007][SOP-007], anything given on or after 1 November runs to 1 January of the year after next (D4).
- [WO-0008][WO-0008] gives approvals one expiry rule & one clock, so every reader lapses an approval at the same moment ([NCR-0017][NCR-0017]).

## Docket

Decisions awaiting the chair, the most pressing first. The Clerk recommends & the chair rules. D1 & D2 were ruled on 2026-12-10; D2's direct commits come back here once the format settles.

**D17. When a release is stamped** ([NCR-0031][NCR-0031], Minor, opened 12/18)

- The Inspector of REL-HRCloud3-v1.1.5 found the stamps & the three documents made before the freeze, as in canon v5.1.5. SOP-005 says to stamp after it.
- Option 1: stamp after the freeze, as written. Option 2: say teams may build on the stamp they're handed, & finish the three documents after the freeze, before the full suite. The chair's word of 12/11, to build on the stamp & test after the freeze, reads like option 2. The Owner & the Quality Manager decide.

**D6. HRProtect's open decisions:** 13 from v0.0.9 & 11 from v0.0.8, none answered in its records since 12/05. Best settled before its sync resumes on the night of 12/18, so the Fable session doesn't spend quota waiting on them.

**D12. HRConvert2's open calls**, from its v4.4.5 to v4.4.7 status notes & its Model pipeline plan

- Whether meshlab2 counts as MeshLab under MN-0003, which didn't renew MeshLab. It is MeshLab's own team's rewrite, its app is named MeshLab, & its Python module is pymeshlab2. On 12/18 the chair chose to build meshlab2 into UNAPPROVED, where it isn't offered, so this waits until it is.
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

- **D4, ruled 12/18** in [MN-0006][MN-0006]: dependency approvals, tool calibrations & claim clearances all come up on 1 January, & what's given on or after 1 November runs to 1 January of the year after next. Every calibration on the registers now expires 2028-01-01, & so do CLR-0001 & CLR-0002.
- **D16, done:** HRConvert2 v4.4.7 passed ([REL-HRConvert2-v4.4.7][REL447]), was pushed on 12/12 & is tagged. [Purple_Team #60][PT60] is merged.
- **D3, done:** canon v5.1.4 is tagged at `5b21cc6`, v5.1.4 with the release gate's workflow, & v5.1.5 at `5775f81`, pushed 12/18.
- **D14, done 12/12,** for [NCR-0027][NCR-0027]: the chair merged the release gate's workflow in HRProprietary #23, HRConvert2 #184, HRCloud3 #17 & HRProtect #8, & reports his comment on HRConvert2 #183 posted. ScanCore has none. NCR-0027 closes once the Purple Team finds the gate required to merge, a branch protection setting the Clerk can't read.
- **D13, ruled 12/12:** option 1, with full focus on HRCloud3. HRProtect next week, with full quota. **Redirected by the chair the same day:** the week went to HRConvert2 v4.4.7 instead.
- **D7, ruled 12/12 & done:** AGENTS.md & SOP-004 point to Town_Hall, non-binding ([MN-0005][MN-0005]).
- **D9's #7 & #9, ruled 12/12** & recorded in [MN-0005][MN-0005]: no release-candidate branches, so releases stay drop-in archives under SOP-005, & #9 done, as [MN-0004][MN-0004] records. #8 is open again, as D9 above. MN-0002's three, which D9 also held, are D15.
- **D10, settled 12/11** in [MN-0004][MN-0004], before the Clerk's sweep caught it. QM-001, SOP-002, SOP-003, SOP-005 & WI-001 to WI-003 are EFFECTIVE, & a change to the quality policy now takes both the Owner's & the Quality Manager's keys. SOP-001, SOP-004 & SOP-006 stay DRAFT for work of their own, & SOP-007 for [NCR-0019][NCR-0019]'s corrections. The corrections in [NCR-0013][NCR-0013], [NCR-0015][NCR-0015] & [NCR-0016][NCR-0016] come to the chair as the Purple Team writes them.
- **D5 & D11** were overtaken by events on 12/12. See the journal.

## The chair's own to-dos

- [x] [NCR-0006][NCR-0006], Major: replace the convention list in the claude.ai Project instructions with a pointer to canon's `Documentation/CODING_CONVENTIONS.txt`. Done 12/10, & the Clerk checked it. The Purple Team closed it on 12/12.
- [x] Release HRConvert2 v4.4.4 to v4.4.6, tagging v4.4.4 & v4.4.6, & HRCloud3 v1.1.3 & v1.1.4. Each passed inspection under [WI-003][WI-003].
- [x] Comment on HRConvert2 #183 with v4.4.6's acceptance & tag decision, in the chair's own words ([NCR-0027][NCR-0027] item 1). Posted 12/12, by the chair's report.
- [x] Push HRConvert2 v4.4.7 with its repository `config.php`, sent as `REPOSITORY-ONLY-Resources-config.php`, committed as `Resources/config.php`. The archive leaves it out, & this is the first release since v4.4.4 whose repository `config.php` changes. Pushed 12/12.
- [ ] After each push, give the product chat its commit, so its tool register pull request can name it.
- [x] Re-run the v4.4.7 tag build's failed jobs (NCR-0030). Re-run around midnight on 12/19. Docker Hub has shown v4.4.7 as `latest` since 12:35 AM. Revoke the old Docker Hub token, if it isn't already.
- [x] Replace HRConvert2's Docker Hub description with the new README copy. Done by 12/19, & the claims [NCR-0029][NCR-0029] takes out are gone from it.
- [x] Blender: see its dependency audit through to your approval. Approved at 12:43 AM on 12/19, with its decisions as written, & no memory figure changed.
- [x] Tag HRConvert2 v4.4.8. Tagged by 12/21.
- [ ] Canon v5.1.6's design freeze. Candidate 1, [WO-0010][WO-0010], is halted for it. [WO-0011][WO-0011], Small, for the Critical [NCR-0035][NCR-0035], isn't in it yet.
- [ ] Decide the shipped Minimum Per Conversion Resources, 128 MiB as it stands. v4.4.8's notes leave it with you.
- [x] HRCloud3 v1.1.5: your own test, the release pull request & the push. Pushed on 12/18 as HRCloud3 #18, the tree [REL-HRCloud3-v1.1.5][REL115] inspected, with no tag, as its approval section says.
- [ ] Run HRConvert2's egress test on the dev machine, to close [NCR-0011][NCR-0011].
- [ ] For next time, if you want inspections on API credits: ask the Purple Team for the launcher, since it's QC's machinery. The Clerk's notes are in the journal of 12/19.
- [ ] On a real host, confirm that `-u` from v5.1.4 adds `--Sign In Upload Pass Window--` by itself, as canon v5.1.5's status note asks.

## The short straw, as the Clerk reads it

By [SOP-004][SOP-004]. The chair rules.

- **The limit on work in progress.** Canon v5.1.6 is being built, so canon starts no other build until it's released. HRConvert2, HRCloud3 & HRProtect may start theirs.
- **1. Urgent.** [NCR-0035][NCR-0035], Critical, opened 12/21, is mended in HRProtect v1.0.0 & open in canon, by [WO-0011][WO-0011], Small. [NCR-0033][NCR-0033], Major & published, is open in canon alone, by WO-0010 in v5.1.6. [NCR-0025][NCR-0025], a WI-001 stub, waits on the chair. [NCR-0018][NCR-0018], Minor, is in HRConvert2's documents. [NCR-0004][NCR-0004] closed with HRProtect v1.0.0.
- **2. Canon lag.** HRConvert2 carries canon v5.1.4, one behind. HRCloud3 & HRProtect are on v5.1.5.
- **3. Neglect.** ScanCore has no status notes, & nothing but the release gate's workflow has landed in it since 12/08.

So: canon, for both urgent NCRs. v5.1.6 carries WO-0010, & WO-0011 is the chair's to place. HRProtect's next work stays on Fable ([WI-002][WI-002]).

## Work by quota

From Purple_Team's [work orders][WO] & open NCRs, sized for the quota in hand.

- **Large:** Canon's pipeline fallback behaviour & the real-time monitor TUI, then its GUI applications. HRProtect's next security features, on Fable. Canon's reconciliation of the products' `ur` changes, which grows with each release. [WO-0007][WO-0007], in progress.
- **Medium:** [WO-0001][WO-0001], a check for convention 22. [WO-0004][WO-0004], xorriso in place of Genisoimage & Syslinux Utils (D12).
- **Small:** [WO-0005][WO-0005], 7-Zip proper. [WO-0008][WO-0008], one clock for approvals, Small to Medium. Canon's corrections for [NCR-0009][NCR-0009], [NCR-0012][NCR-0012], [NCR-0014][NCR-0014] & [NCR-0026][NCR-0026]. HRConvert2's for [NCR-0018][NCR-0018]; those for [NCR-0024][NCR-0024] & [NCR-0029][NCR-0029] are in v4.4.8. Canon's [WO-0009][WO-0009], a header template that claims no hardware.

## Blocked

- [WO-0006][WO-0006] waits on the chair (D8).
- [NCR-0011][NCR-0011] waits on the egress test on a real host.
- [NCR-0027][NCR-0027] waits on the Purple Team's check of the chair's comment & of branch protection (D14).
- [NCR-0025][NCR-0025] waits on the chair's decision to release it. Its stub lists every exposed product as fixed.

## Calendar

- **The holidays:** the chair expects little time over the next two weeks.
- **12/18:** HRCloud3 v1.1.5 pushed, untagged. HRConvert2 v4.4.8 finishing development, its dependency audit under way. HRProtect's sync under way, with a real-time monitor TUI to follow.
- **12/19:** HRConvert2 v4.4.8 held by [HOLD-0005][HOLD-0005], then on re-inspection by HOLD-0006, & passed at 10:17 PM ([Purple_Team #80][PT80]), & was pushed at 11:38 PM. NCR-0030 closed ([Purple_Team #81][PT81]). The real-time monitor TUI moves to canon, & HRProtect's next work is security features.
- **12/20:** HRProtect v1.0.0 in final inspection, from the Purple Team QM's prompt. HRConvert2 v4.4.8 waits on its tag.
- **12/21:** HRProtect v1.0.0 passed, pushed as HRProtect #9 & tagged. WO-0003 done & NCR-0004 closed. HRConvert2 v4.4.8 tagged. NCR-0035, Critical, opened. Canon v5.1.6 at candidate 1, for NCR-0033, halted for the design freeze.
- **By 12/31:** HRProtect's sync pushed, so its users have the renewals.
- **2027-01-01:** 2026's dependency approvals lapse wherever they haven't been renewed, & so does every tool calibration given in 2026 (D4).
- **Q1 2027:** triage the never-audited dependencies, parsers of untrusted input first, as [WO-0003][WO-0003] lays out.
- **Before 2028-01-01:** [WO-0004][WO-0004], [WO-0005][WO-0005] & [WO-0006][WO-0006].
- **Every two weeks or so:** the planning document, & a quality pass from each product that reads one component by hand ([SOP-006][SOP-006]). No management review is recorded yet, so the next planning document makes MR-0001.
- **Each release:** the three documents, the chair's approval line, inspection under WI-003, & the chair's own test before pushing. Before merging, the release pull request's Owner acceptance, in the chair's own words, & its Tag section, written in the description, not in comments, since the release gate reads only the description ([NCR-0027][NCR-0027]).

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
[NCR-0024]: https://github.com/zelon88/Purple_Team/blob/HEAD/RECORDS/NCR/NCR-0024.md
[NCR-0025]: https://github.com/zelon88/Purple_Team/blob/HEAD/RECORDS/NCR/NCR-0025.md
[NCR-0027]: https://github.com/zelon88/Purple_Team/blob/HEAD/RECORDS/NCR/NCR-0027.md
[NCR-0029]: https://github.com/zelon88/Purple_Team/blob/HEAD/RECORDS/NCR/NCR-0029.md
[NCR-0031]: https://github.com/zelon88/Purple_Team/blob/HEAD/RECORDS/NCR/NCR-0031.md
[REL115]: https://github.com/zelon88/Purple_Team/blob/HEAD/RECORDS/RELEASES/REL-HRCloud3-v1.1.5.md
[REL448]: https://github.com/zelon88/Purple_Team/blob/HEAD/RECORDS/RELEASES/REL-HRConvert2-v4.4.8.md
[HOLD-0005]: https://github.com/zelon88/Purple_Team/blob/HEAD/RECORDS/HOLDS/HOLD-0005.md
[CLR1]: https://github.com/zelon88/Purple_Team/blob/HEAD/RECORDS/CLEARANCES/CLR-0001.md
[CLR2]: https://github.com/zelon88/Purple_Team/blob/HEAD/RECORDS/CLEARANCES/CLR-0002.md
[NCR-0026]: https://github.com/zelon88/Purple_Team/blob/HEAD/RECORDS/NCR/NCR-0026.md
[REL447]: https://github.com/zelon88/Purple_Team/blob/HEAD/RECORDS/RELEASES/REL-HRConvert2-v4.4.7.md
[REL514]: https://github.com/zelon88/Purple_Team/blob/HEAD/RECORDS/RELEASES/REL-HRProprietary-v5.1.4.md
[MN-0001]: https://github.com/zelon88/Purple_Team/blob/HEAD/MEETINGS/MN-0001.md
[MN-0002]: https://github.com/zelon88/Purple_Team/blob/HEAD/MEETINGS/MN-0002.md
[MN-0004]: https://github.com/zelon88/Purple_Team/blob/HEAD/MEETINGS/MN-0004.md
[MN-0005]: https://github.com/zelon88/Purple_Team/blob/HEAD/MEETINGS/MN-0005.md
[MN-0006]: https://github.com/zelon88/Purple_Team/blob/HEAD/MEETINGS/MN-0006.md
[WO-0009]: https://github.com/zelon88/Purple_Team/blob/HEAD/WORK_ORDERS/WO-0009_HEADER_HARDWARE_LINE.md
[PT60]: https://github.com/zelon88/Purple_Team/pull/60
[PT80]: https://github.com/zelon88/Purple_Team/pull/80
[PT81]: https://github.com/zelon88/Purple_Team/pull/81
[NCR-0033]: https://github.com/zelon88/Purple_Team/blob/HEAD/RECORDS/NCR/NCR-0033.md
[NCR-0035]: https://github.com/zelon88/Purple_Team/blob/HEAD/RECORDS/NCR/NCR-0035.md
[WO-0010]: https://github.com/zelon88/Purple_Team/blob/HEAD/WORK_ORDERS/WO-0010_MODEL_PIPELINE_GATE.md
[WO-0011]: https://github.com/zelon88/Purple_Team/blob/HEAD/WORK_ORDERS/WO-0011_ROOT_SANDBOX_PROC_SYS.md
[RELHRP100]: https://github.com/zelon88/Purple_Team/blob/HEAD/RECORDS/RELEASES/REL-HRProtect-v1.0.0.md
[HRC188]: https://github.com/zelon88/HRConvert2/pull/188
[SOP-004]: https://github.com/zelon88/Purple_Team/blob/HEAD/SOP/SOP-004_ORCHESTRATION.md
[SOP-006]: https://github.com/zelon88/Purple_Team/blob/HEAD/SOP/SOP-006_PLANNING_AND_QUALITY_CYCLE.md
[SOP-007]: https://github.com/zelon88/Purple_Team/blob/HEAD/SOP/SOP-007_TEST_AND_TOOL_REGISTRATION.md
[WI-002]: https://github.com/zelon88/Purple_Team/blob/HEAD/WI/WI-002_QUALIFIED_MODELS.md
[WI-003]: https://github.com/zelon88/Purple_Team/blob/HEAD/WI/WI-003_RELEASE_INSPECTION.md
