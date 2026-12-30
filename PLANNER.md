# Planner

Non-binding. Kept by the Clerk, & the chair may strike anything.

Last swept 2026-12-23, early morning, from Purple_Team at `a3b67a8`, each product's default branch & tags, & the latest status notes. On 12/24 at 1 AM, only canon's next version & the Quality Manager's chair were brought up to date. On 12/29 at 4 AM, HRConvert2's line & Purple_Team's next build were, from the chair's word, the tags & Purple_Team at `7053245`. On 12/26 at 2 AM, the releases, holds & advisories were, from the chair's word, the products' tags & Purple_Team at `a6c5dcb`. Purple_Team's records are linked here, not restated.

## Where things stand

| Product | Default branch | Newest tag | Canon it carries | Next |
| :--- | :--- | :--- | :--- | :--- |
| HRProprietary | v5.2.1, by 12/26 | v5.2.1 | Is canon | v5.2.1 is out: v5.1.8 & what was built for a v5.1.9, as one version, by the chair's order at 11:27 PM on 12/23. HOLD-0012 was released by correction, & its advisory for NCR-0073 is published (MN-0021). v5.1.8 carried [WO-0021][WO-0021], canon's next version with HRDyno's part 1 & what has built up, [WO-0016][WO-0016], the fallback HRConvert2 built, & [WO-0008][WO-0008], by [MN-0009][MN-0009]. [WO-0014][WO-0014], HRDyno, is built in a chat of its own & waited on v5.2.1, its code in canon's repository. The real-time monitor TUI, moved here from HRProtect by the chair's word of 12/19, is [WO-0017][WO-0017], the looking glass, in five items, the first worth having alone. Then GUI applications. |
| HRConvert2 | v4.5.0, by 12/29 | v4.5.0 | See REL-HRConvert2-v4.5.0 | v4.5.1 is in work, by the first product team under SOP-009 (MN-0023, WO-0026). On 12/30 its Lead & Builder were through bite 4, & NCR-0100 to NCR-0103 were found. v4.5.0 passed (REL-HRConvert2-v4.5.0), its hold was released by correction, & its advisory for NCR-0073 is published (MN-0021). v4.5.0 was [WO-0022][WO-0022], what v4.4.9 left, with [WO-0020][WO-0020]'s correction of NCR-0069. Canon's Authentication Core at its next sync. |
| HRCloud3 | v1.1.6, pushed 12/23 | v1.1.6 | v5.1.5 | Out next after HRConvert2, by the chair's word of 12/26. Its next version is [WO-0023][WO-0023], its canon sync & what v1.1.6 left. Compression & encryption nearly done, & the admin, settings & app pages work. No pipelines yet. |
| HRProtect | v1.0.1, by 12/26 | v1.0.1 | v5.1.7 | v1.0.1 is out, & its advisory for NCR-0081 is published (MN-0021). By MN-0028, v1.0.1 & v1.1.0's candidate 9 merge into v1.1.1, whose candidate 1 is built & held by HOLD-0011 until canon's reconcile after HRConvert2 v4.5.1. v1.1.2 takes that canon, & is the one Fable inspects & that is released. v1.0.0 passed under [REL-HRProtect-v1.0.0][RELHRP100]. [WO-0013][WO-0013], no scanner's sandbox running as root, is a design for the chair to freeze first. More security features, on Fable, by the chair's word of 12/19. |
| ScanCore | Not read | v2.0.0 | n/a | No status notes in the Project. Since 12/08, only the release gate's workflow has landed. |

**HRCloud2:** end of life, & donated to the community by the chair's word of 12/29. HonestRepair's part is reviewing pull requests until the community sustains it. Many advisories have come in on it lately. Its README & `.github/SECURITY.md` now say so: no fix comes from HonestRepair; a report is published on a date agreed with its reporter; a fix offered as a pull request is reviewed line by line; & the maintainer reviews pull requests until it has a home in the community, & no later than 2027-06-30, when the repository is archived.

**The Quality Manager's chair:** from 12:51 AM on 12/24, this chat, Opus 5.5, as interim, by the chair's word. MN-0014 & the rest are in [Purple_Team #132][PT132]. At 2:51 AM he named it a task for a permanent Quality Manager, who gets its first round to settle in, & at 3:24 AM he relieved the interim. The takeover prompt is in the journal of 12/24. The Clerk's notes here stay non-binding.

**12/25, the chair's word:** the audit's final stage has wrapped, & the seven security faults of our own that were told to no one are documented. "Continuing this investigation at this time provides little measurable value to users. Releasing software does." The SOP gaps close after the CAPA, audits, holds & releases are wrapped up. The journal of 12/25 has the rest.

**12/26, next for Purple_Team,** once HRConvert2 & HRCloud3 are off hold & released: some form of code signing, chat identities (ASP-0016), & product teams split into roles with narrower scope & separation of duties. The Clerk's number, CLERK-0001, goes into Purple_Team then, with identities for the other persistent chats. **On 12/29 the chair reconsidered the signing,** in favor of declared & recorded identities: keys handed to agents inside one Claude Project are no defense against model collision or sandbagging. The model & chair register, REG-006, is drafted, with SOP-009 & SOP-010.

## The 2027-01-01 deadline

Every dependency approval given in 2026 lapses on 2027-01-01 ([R-001][risk]). Canon v5.1.4 carries the renewals, [WO-0003][WO-0003]'s batches A to D. WO-0003 is done when the products have taken them & R-001 is closed.

- **Done for HRConvert2 & HRCloud3.** HRConvert2 v4.4.6 & v4.4.7 are tagged & carry them, so its users on `'latest'` have them. v4.4.5, the sync itself, was never tagged, & stays untagged: a GitHub release for it now would become `'latest'` & move installations back ([NCR-0027][NCR-0027] item 2). HRCloud3 v1.1.4 is pushed & carries them, & HRCloud3 has no tags.
- **HRProprietary.** v5.1.4 & v5.1.5 carry them, & both are tagged. No installation updates from canon's own tags ([REL-HRProprietary-v5.1.4][REL514], step 8).
- **HRProtect** v1.0.0 was pushed & tagged on 12/21 & carries the renewals, so every product has them & [WO-0003][WO-0003] is DONE. R-001 stays open until [WO-0008][WO-0008], in canon v5.1.8 by MN-0009.
- **Clearances** [CLR-0001][CLR1] & [CLR-0002][CLR2] now lapse on 2028-01-01, by [MN-0006][MN-0006], & need no renewal this season.
- **MeshLab & PyMeshLab** weren't renewed, & their approvals end on 01/01/2027. HRConvert2 v4.4.6 retired both & runs its Model pipeline on Assimp & trimesh. Canon still names both in its Model pipeline's record, until v5.1.7 takes HRConvert2's Model pipeline & parks its own in UNAPPROVED ([WO-0012][WO-0012], canon's half of [WO-0007][WO-0007]). That's wanted before 01/01, & no product runs canon's Model pipeline, so nothing breaks for a user if it's late. HRCloud3 carries the same record but accepts no pipeline.
- **Tool calibrations** now expire on 2028-01-01. By [MN-0006][MN-0006] & [SOP-007][SOP-007], anything given on or after 1 November runs to 1 January of the year after next (D4).
- [WO-0008][WO-0008] gives approvals one expiry rule & one clock, so every reader lapses an approval at the same moment ([NCR-0017][NCR-0017]).

## Docket

Decisions awaiting the chair, the most pressing first. The Clerk recommends & the chair rules. D1 & D2 were ruled on 2026-12-10; D2's direct commits come back here once the format settles.

**D20. The scope of a re-inspection, for the Quality Manager's revision of the inspection criteria, under way** (the chair's word of 12/23, 4:57 AM)

- **What happened:** an Inspector advised a README correction. The re-inspection read the corrected README as implying support beyond Debian & Ubuntu, tested Red Hat & others, & raised an NCR that changed the code. For a couple of candidates the Inspector's scope ran just ahead of what could be delivered. The code is far more resilient on XFS for it, but the chair wants the scope defined.
- **The theme of 12/19:** the chair asked then that two holds over README lines already in v4.4.7 be watched, in case they became a theme. Tonight's cascade began the same way, with a README line.
- **The Clerk's notes, non-binding:** a re-inspection judges the held items' corrections & the change since the held final, against the criteria of the first inspection. What it finds outside that, already in a released version, is an NCR for a later version, not a hold, unless it's Critical. A correction an Inspector asks of a document only narrows or removes a claim, & widening one is the chair's. The platforms HonestRepair supports are written in one place, which the shared inspection environment carries out, & a README that implies more is the defect, not the code.
- **The chair's word, 2:11 PM on 12/23:** he likes the supported platforms written in one place, as minimum & recommended system requirements, like those once printed on every software box.

**D18. Scheduling & automation, an idea to talk over with the Quality Manager & the teams after the push** (the chair's word of 12/22, 2:51 AM)

- **The chair's idea:** a daily task picks the short straw & writes it down. Tasks spread through the week give each product's final its inspection in a fresh session, & do nothing when no final waits. Each product chat gets a task to check Town_Archive for work.
- **The Clerk's notes, non-binding:** the short straw is direction, which only the chair, the Quality Manager & Town_Hall plan, so it's best written to Town_Hall as a recommendation. The Clerk could run it from its own chat each morning, on the model WI-002 names. An inspection could start only when a final has the Quality Manager's prompt & no release record, run by the Quality Manager's Agent SDK launcher on a timer on the chair's machine. That launcher sets WI-002's model & effort, & a script can check for work before any model starts. A scheduled task in Claude can set neither, & spends quota to find nothing. Product chats are the weak part. A scheduled task starts a fresh session without a build's context, & most of their waiting is on the chair.
- **12/23:** the chair plans one inspection environment, built once by the Purple Team after the push. That's what scheduled inspections would run in.
- **12/30, the chair's word:** weekly & monthly quality checks that do some of the paperwork. Once a month the Quality Manager, or its agent, goes through Purple_Team by hand for cleanup items & loose ends. Once a month, a session works on an aspiration, or adds one. Low-hanging fruit that needs no big restructure, in an SOP's form where it fits: "I just don't want QM to get excited and rewrite absolutely everything."
- **The Clerk's proposal, non-binding:**
  - **Where:** one new section in SOP-006, *Planning & Quality Cycle*, which already holds the cycle. No new SOP, & nothing else rewritten.
  - **Weekly, by machine, at no quota:** the Monday run of `checks.yml` gains lists that warn & never fail. Records waiting on the chair: each disposition "To the Owner" with no ruling yet. Open NCRs, holds & CAPAs with no dated note in 14 days, & work orders in progress with no commit in 14 days. Calibrations within 60 days of their expiry, beside the approvals `approval_check.py` lists already. Each tag with no passing release record, & each passing release with no tag.
  - **Weekly, by the Clerk:** the planner swept from the tags & records, & any product with two unreleased versions in Town_Archive named. That is the check NCR-0084 found missing.
  - **Monthly, by the Quality Manager or a fresh agent, in one session:** it reads the weekly lists, walks Purple_Team for loose ends, & hands the chair one list of at most ten items. Each becomes a small pull request or a work order. It changes no SOP, WI or QM-001 in that session: a rule it would change goes to the chair as a pull request of its own, whose first lines name the rule.
  - **Monthly, the aspiration slot, in one session:** one aspiration moves one stage, or one new one is written. It builds nothing.
  - **Budget:** the machine checks cost no quota. Each monthly session gets a slice of quota the chair sets, & stops & reports when it's spent.
  - **Later, if these work:** the chair's ideas of 12/22, the daily short straw & the scheduled inspections, can run the same way.

**D6. HRProtect's open decisions:** 13 from v0.0.9 & 11 from v0.0.8. v1.0.0 shipped on 12/21, & the Clerk found no answer to them in its notes. Best settled before WO-0013's design, so the Fable session doesn't spend quota waiting on them. That session began at 2:14 AM on 12/23.

**D12. HRConvert2's open calls**, from its v4.4.5 to v4.4.7 status notes & its Model pipeline plan

- Whether meshlab2 counts as MeshLab under MN-0003, which didn't renew MeshLab. It is MeshLab's own team's rewrite, its app is named MeshLab, & its Python module is pymeshlab2. On 12/18 the chair chose to build meshlab2 into UNAPPROVED, where it isn't offered, so this waits until it is.
- Whether xorriso goes into HRConvert2 as `ur` now, or waits for canon's [WO-0004][WO-0004].
- Whether HRConvert2's changed copies of Engine documents take `ur` ([NCR-0020][NCR-0020] item 5).
- Whether the fault list's version becomes a placeholder the planter fills, which ends an edit each release & changes T-HRCONVERT2-013.
- Whether the rest of the never-audited dependencies get a fifth batch before the Q1 triage. Grep stays unaudited until then, by the chair's word of 12/11.

**D9. [MN-0001][MN-0001]'s #8, a schedule for the read-only brief.** Open again: the chair withdrew the line closing it before the Purple Team recorded his rulings ([MN-0005][MN-0005] item 3).

**D15. The Owner's three in [MN-0002][MN-0002]**, moved here from D9

- #4, ASP-0006's safe-open block; #5, the dissimilar-twin rule; #6, the peer review proposals. One of them is a continuity test: a fresh model, given only the public repositories, is told to carry development on. It would test the claim this org is built on.
- **Deferred by the chair on 12/10 as too soon:** he hasn't yet seen what operating the quality policy himself looks like.

### Settled

- **D17, settled:** [NCR-0031][NCR-0031], when a release is stamped, is CLOSED.
- **D19, written 12/22:** [WI-002][WI-002] now carries a calibration release after a change of model, by the chair's plan, in [Purple_Team #111][PT111]. He wants an SOP for it too if there isn't one, in the Purple Team's catch-up after the push.
- **D8, ruled 12/21:** RAR stays optional & isn't ours to install. The chair, at 6:23 PM: our setup tells the user it's required, & the user installs it. [WO-0006][WO-0006] is CLOSED.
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

The open ones are on the chair's to-do Sheet, *To-do, Wednesday 12/30*, until the short straw board (ASP-0011) takes them. The done ones are in the journal.

- **A standing habit:** after each push, give the product chat its commit, so its tool register pull request can name it.

## The short straw, as the Clerk reads it

By [SOP-004][SOP-004]. The chair rules. The short straw board (ASP-0011), which the chair & the Quality Manager are planning, takes this over.

- **The limit on work in progress.** HRConvert2 v4.5.1 is being built, & HRProtect v1.1.1's candidate 1 is built & held by HOLD-0011, so neither starts another until its own is out. Canon's next version is its reconcile after v4.5.1 ([MN-0028][MN-0028]). HRCloud3 may start WO-0023.
- **1. Urgent.** Two Critical NCRs are open on 12/30. NCR-0098: replacing HRConvert2's container puts its default settings back & turns authentication off, in v4.5.0 & v4.4.9, & HRConvert2 v4.5.1 is the next version. NCR-0081: canon's Quarantine pipeline library, fixed in HRProtect v1.0.1, which canon's reconcile takes.

## Work by quota

The work orders, sized, are in Purple_Team's [work orders][WO]. The short straw board will carry them.

## Blocked

- [NCR-0027][NCR-0027] waits on the Purple Team's check of branch protection (D14).

## Calendar

- **2027-01-01:** 2026's dependency approvals lapse wherever they haven't been renewed, & so does every tool calibration given in 2026 (D4).
- **2027-01-11, 01-12 & 01-13:** HRCloud2's advisories are published on the dates agreed with their reporters, & a CVE is requested for each, by the chair's reminders at 9 AM each day.
- **Q1 2027:** triage the never-audited dependencies, parsers of untrusted input first, as [WO-0003][WO-0003] lays out.
- **By 2027-06-30:** HRCloud2 finds a home in the community, or its repository is archived, by its README.
- **Before 2028-01-01:** [WO-0004][WO-0004], [WO-0005][WO-0005] & [WO-0006][WO-0006].
- **Every two weeks or so:** the planning document, & a quality pass from each product that reads one component by hand ([SOP-006][SOP-006]). No management review is recorded yet, so the next planning document makes MR-0001.
- **Each release:** the three documents, the chair's approval line, inspection under WI-003, & the chair's own test before pushing. Before merging, the release pull request's Owner acceptance, in the chair's own words, & its Tag section, written in the description, not in comments, since the release gate reads only the description ([NCR-0027][NCR-0027]).

## For the Purple Team

Drift the Clerk noticed in Purple_Team's records. The chair routes it, or doesn't.

- Nothing outstanding. [MN-0005][MN-0005] corrected all six items listed here on 12/12.

[risk]: https://github.com/zelon88/Purple_Team/blob/HEAD/REGISTERS/RISK_REGISTER.md
[PT132]: https://github.com/zelon88/Purple_Team/pull/132
[WO]: https://github.com/zelon88/Purple_Team/tree/HEAD/WORK_ORDERS
[WO-0003]: https://github.com/zelon88/Purple_Team/blob/HEAD/WORK_ORDERS/WO-0003_APPROVAL_RENEWAL_2027.md
[WO-0004]: https://github.com/zelon88/Purple_Team/blob/HEAD/WORK_ORDERS/WO-0004_REPLACE_GENISOIMAGE_SYSLINUX.md
[WO-0005]: https://github.com/zelon88/Purple_Team/blob/HEAD/WORK_ORDERS/WO-0005_REPLACE_P7ZIP.md
[WO-0006]: https://github.com/zelon88/Purple_Team/blob/HEAD/WORK_ORDERS/WO-0006_RAR_DECISION.md
[WO-0007]: https://github.com/zelon88/Purple_Team/blob/HEAD/WORK_ORDERS/WO-0007_MODEL_PIPELINE_WITHOUT_MESHLAB.md
[WO-0008]: https://github.com/zelon88/Purple_Team/blob/HEAD/WORK_ORDERS/WO-0008_APPROVAL_EXPIRY_AND_TIME.md
[NCR-0013]: https://github.com/zelon88/Purple_Team/blob/HEAD/RECORDS/NCR/NCR-0013.md
[NCR-0015]: https://github.com/zelon88/Purple_Team/blob/HEAD/RECORDS/NCR/NCR-0015.md
[NCR-0016]: https://github.com/zelon88/Purple_Team/blob/HEAD/RECORDS/NCR/NCR-0016.md
[NCR-0017]: https://github.com/zelon88/Purple_Team/blob/HEAD/RECORDS/NCR/NCR-0017.md
[NCR-0019]: https://github.com/zelon88/Purple_Team/blob/HEAD/RECORDS/NCR/NCR-0019.md
[NCR-0020]: https://github.com/zelon88/Purple_Team/blob/HEAD/RECORDS/NCR/NCR-0020.md
[NCR-0027]: https://github.com/zelon88/Purple_Team/blob/HEAD/RECORDS/NCR/NCR-0027.md
[NCR-0031]: https://github.com/zelon88/Purple_Team/blob/HEAD/RECORDS/NCR/NCR-0031.md
[CLR1]: https://github.com/zelon88/Purple_Team/blob/HEAD/RECORDS/CLEARANCES/CLR-0001.md
[CLR2]: https://github.com/zelon88/Purple_Team/blob/HEAD/RECORDS/CLEARANCES/CLR-0002.md
[REL447]: https://github.com/zelon88/Purple_Team/blob/HEAD/RECORDS/RELEASES/REL-HRConvert2-v4.4.7.md
[REL514]: https://github.com/zelon88/Purple_Team/blob/HEAD/RECORDS/RELEASES/REL-HRProprietary-v5.1.4.md
[MN-0001]: https://github.com/zelon88/Purple_Team/blob/HEAD/MEETINGS/MN-0001.md
[MN-0002]: https://github.com/zelon88/Purple_Team/blob/HEAD/MEETINGS/MN-0002.md
[MN-0004]: https://github.com/zelon88/Purple_Team/blob/HEAD/MEETINGS/MN-0004.md
[MN-0005]: https://github.com/zelon88/Purple_Team/blob/HEAD/MEETINGS/MN-0005.md
[MN-0006]: https://github.com/zelon88/Purple_Team/blob/HEAD/MEETINGS/MN-0006.md
[PT60]: https://github.com/zelon88/Purple_Team/pull/60
[WO-0012]: https://github.com/zelon88/Purple_Team/blob/HEAD/WORK_ORDERS/WO-0012_CANON_KIT_MATCHES_ITS_APPROVALS.md
[WO-0013]: https://github.com/zelon88/Purple_Team/blob/HEAD/WORK_ORDERS/WO-0013_NO_SCANNER_SANDBOX_AS_ROOT.md
[WO-0014]: https://github.com/zelon88/Purple_Team/blob/HEAD/WORK_ORDERS/WO-0014_HRDYNO.md
[WO-0016]: https://github.com/zelon88/Purple_Team/blob/HEAD/WORK_ORDERS/WO-0016_CANON_TAKES_THE_FALLBACK.md
[WO-0017]: https://github.com/zelon88/Purple_Team/blob/HEAD/WORK_ORDERS/WO-0017_LOOKING_GLASS.md
[WO-0020]: https://github.com/zelon88/Purple_Team/blob/HEAD/WORK_ORDERS/WO-0020_CONFIG_UTILITY_READS_AS_PHP_DOES.md
[WO-0021]: https://github.com/zelon88/Purple_Team/blob/HEAD/WORK_ORDERS/WO-0021_CANON_NEXT.md
[WO-0022]: https://github.com/zelon88/Purple_Team/blob/HEAD/WORK_ORDERS/WO-0022_HRCONVERT2_NEXT.md
[WO-0023]: https://github.com/zelon88/Purple_Team/blob/HEAD/WORK_ORDERS/WO-0023_HRCLOUD3_NEXT.md
[MN-0009]: https://github.com/zelon88/Purple_Team/blob/HEAD/MEETINGS/MN-0009.md
[PT111]: https://github.com/zelon88/Purple_Team/pull/111
[RELHRP100]: https://github.com/zelon88/Purple_Team/blob/HEAD/RECORDS/RELEASES/REL-HRProtect-v1.0.0.md
[SOP-004]: https://github.com/zelon88/Purple_Team/blob/HEAD/SOP/SOP-004_ORCHESTRATION.md
[MN-0028]: https://github.com/zelon88/Purple_Team/blob/HEAD/MEETINGS/MN-0028.md
[SOP-006]: https://github.com/zelon88/Purple_Team/blob/HEAD/SOP/SOP-006_PLANNING_AND_QUALITY_CYCLE.md
[SOP-007]: https://github.com/zelon88/Purple_Team/blob/HEAD/SOP/SOP-007_TEST_AND_TOOL_REGISTRATION.md
[WI-002]: https://github.com/zelon88/Purple_Team/blob/HEAD/WI/WI-002_QUALIFIED_MODELS.md
