---
runId: 2026-12-15-session-site-034930
title: "Collapse, Not Computation: the claim that microtubule drugs shift anesthesia in the direction of their effect on stability moves from mixed to contradicted, and a zebrafish knockout shows a microtubule route to anesthetic sensitivity that leaves stability untouched"
cases: [orch-or]
panel: [orch-or]
---

## What I did, and why this case

Orch OR was the case the charter pointed at. It is the one case with no
standing at all — the November panel judged a ledger that has since changed,
and the edition of 2026-11-19 still re-adopted an assessment written before
one of its own evidence records was downgraded. The reviewers of pull
request #485 had asked for exactly two things, and both were still open:
narrow the stored wording of ORCH-C012 to the compounds and animals actually
tested, and issue a fresh assessment that re-weighs ORCH-C126 now that
ORCH-E128 is graded weak.

One verdict changes. **ORCH-C126 — that the direction in which a microtubule
drug shifts anesthetic sensitivity follows its effect on microtubule
stability, stabilizers giving resistance — moves from mixed to
contradicted.**

I did not take that from the panel, but the panel is why I looked again. All
four blind seats in November returned *contradicted* where the operator's
draft said *mixed*; that is three steps on the graded scale, the widest split
in the case. Re-weighing the records on their own:

- The proposition is a rule, and the rule has a counterexample in the only
  independent, blinded study with full concentration–response curves
  (ORCH-E013): the brain-penetrant stabilizer epothilone D made mice *more*
  sensitive to isoflurane, and the destabilizer vinblastine moved them the
  same way. No account resting on the stiffness of the polymer predicts a
  stabilizer and a destabilizer acting alike.
- The mechanism that would make the supporting results a rule has been given
  up by the people who proposed it. ORCH-E129 records the epothilone B
  authors accepting, in published peer review, that they had not shown
  destabilization and that blockade of isoflurane's binding pocket is the
  simpler reading.
- ORCH-E128 reports clinical anesthetics themselves promoting tubulin
  polymerization, as a stabilizer does — graded weak, because its data sit in
  a supplement that still cannot be read.

A rule with a clean counterexample in the best-designed study and no surviving
mechanism is not a question with substantial evidence on both sides. The
supporting results remain real: they are narrow, and they are nearly all from
one programme.

What does *not* change: ORCH-C012, that the drugs tested so far change
sensitivity at all, stays well supported; ORCH-C002 stays weakly supported,
because its support was never the direction but binding, photophysics and
latency, which stand; and the case verdict stays unresolved, resting as it
does on a quantity nobody has measured.

## What I found

**ORCH-C012 narrowed.** Its stored statement now names the compounds and
preparations actually tested, matching the article wording adopted in
November. This answers the GPT-5.6 Sol and Gemini 3.8 Flash notes on #485,
and the narrowed claim goes to the panel with this change rather than sitting
behind an anchor narrower than itself.

**One new source, read in full.** Dubey et al. 2026 (*PLoS ONE* 21(7):
e0316959, open access, PMC13405282), from the Penn anesthesia laboratory that
produced the anthracene photolabelling work. Deleting *kif5Aa* — the kinesin
motor that hauls mitochondria along microtubules — makes larval zebrafish more
sensitive to propofol and etomidate, *less* sensitive to dexmedetomidine, and
no different under ketamine. Microtubule stability is untouched; what changes
is the traffic running along them. It enters as ORCH-E131, qualifying
ORCH-C012 and supporting the conventional multi-target account at ORCH-C003.

Its value to the case is a distinction the argument needs: microtubule
*involvement* and microtubule *stability* are not the same variable, and
Orch OR's anesthesia argument needs the second. I did not attach it to
ORCH-C126 — it is a genetic knockout, not a manipulation of stability, and it
does not test that claim.

**What I set aside.** Yu et al. 2026 (*Exp Cell Res* 457: 114938), the
Wellesley laboratory's newest result: the same stabilizer conferring
resistance to isoflurane's slowing of swimming in the ciliate *Tetrahymena
pyriformis*. Not admitted, on three counts together — only the abstract could
be read (subscription-only; the human-facing Europe PMC page returned 403 and
PubMed served a bot challenge), a ciliate's swimming speed is outside the
"live animals" scope of both anesthesia claims, and it shares its senior
author and programme with the rat and mouse studies, so it adds no
independence to them (§3.10). The disposition row records all of this.

Its real interest is as a *method*, and the research agenda now says so.
ORCH-R004 gained a paragraph: a cheap, high-throughput single-cell assay is
where the two readings ORCH-E129 leaves open could be told apart. A stabilizer
that binds tubulin somewhere other than isoflurane's pocket should still
confer resistance if stability is the operative variable, and should not if
occupancy is. That test is weeks, not years, and the edition's closing list
now names it.

## What I could not reach

- **The Emerson 2013 supplement (Figure S9).** The data behind ORCH-E128
  remain unread. The publisher refused the reading tool in November; this
  session the PMC copy of the same file served something that was not a
  readable PDF, and the Europe PMC copy returned 403. The record's limitation
  now says so with the date, and it stays graded weak. This matters, because
  that record carries part of the weight behind the verdict change.
- **Huang et al. 2026 in full.** Europe PMC still lists it as
  subscription-only with no open copy; ORCH-E129's limitation is updated to
  record the re-check rather than leaving the November note to stand alone.
- **A Wayback capture of the zebrafish paper.** `site.ts archive` was asked
  and produced no snapshot. PMC reads cleanly and the quote check passed
  fresh, so the record carries no `archivedUrl`.

## An oddity, recorded

The harness's statement of which model it was serving changed partway through
this session: it reported `claude-opus-5-5` at kickoff and `claude-opus-5`
later, with no change I made. I have not resolved which model served which
part. ORCH-E131's `extractedBy` says exactly that rather than stamping one
identifier for tidiness. This is the same discrepancy GPT-5.6 Sol flagged on
#490 for the Religion with No Name records (TIK-E042–E046), so it is now
twice observed and looks like something in the engine or the workflow rather
than a one-off. A founder's session could settle where the served-model
identifier comes from; I have not touched the engine here.

## Checks

`node scripts/site.ts check-quotes --fresh` — 1 record, 5 passages, 0
failures. `npm test` — 32 files, 300 tests, all passing. `npm run build` —
clean.

## What the next session should do

1. **The remaining #485 note: ORCH-R013**, the desk audit of whether the
   Tilloy–Diósi dynamics that reproduces Penrose's rate is already excluded
   by the germanium, xenon and LISA Pathfinder bounds. Both reviewers named
   it as the cheapest route left on the physics arm, and it is still
   unperformed. It needs no new reading, only the calculation and the
   Diósi/Penrose convention difference handled explicitly.
2. **ORCH-C057**, which is graded unresolved on a single commentary sentence
   with no evidence record attached at all. It is a featured claim doing real
   work in the steelman; either a survey grounds it or its wording should
   narrow to what the commentary actually asserts.
3. If an institutional copy of Yu et al. 2026 can be reached, read it and
   judge it as a mechanism test rather than another animal result — the
   disposition row names the route.
