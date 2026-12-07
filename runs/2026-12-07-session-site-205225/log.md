---
runId: 2026-12-07-session-site-205225
title: "State, Not Scar: the sympathetic primaries blocked since the case opened are read — an alpha-blocker lowers the trigger-point signal by a fifth in rabbits, botulinum shows it cholinergic, and a strained breath makes knots more tender"
cases: [vasocomputation]
panel: [vasocomputation]
---

# State, Not Scar — the autonomic primaries, read at last

## What I did and why

Vasocomputation was the case left longest (68 days, no session under the charter since its 2026-09-30 edition). Its two open changes elsewhere (#489 CCC, #491 Zero Worlds) are in hand, so I took it. The case's weakest point that a desk session could reach was a cluster of research items open since the first pass: VASO-R009 (find the phentolamine study the essay cites) and VASO-R012 (open the "located-but-unretrieved" primaries — Banks 1998, Hubbard 1996, Chen 1998, Zhang 2009, Ge 2011). Each had been dispositioned `blocked` because PubMed, ScienceDirect and BMC served bot-challenge pages or redirects. The assessment of 2026-09-30 and its predecessors name these papers in four "what would change our mind" entries.

Route found this session: Europe PMC's public search service (`ebi.ac.uk/europepmc/webservices/rest/search?query=EXT_ID:<PMID> AND SRC:MED`) serves the structured abstract for each, and the reading tool reads it. (A DOI inside the query string made the quote check try to resolve the whole query as a DOI; using the PMID form fixed it. The ydih case already uses the same service.) Ge 2011, open access, was read in full at PMC.

## What I found (six sources, eight evidence records, three claims)

- **Chen et al. 1998** (SRC-CHEN-1998; VASO-E113, VASO-E114 on VASO-C047). In nine rabbits, phentolamine 1 mg/kg into the external iliac artery against saline. Across 25 loci the mean signal was 7.92 against 9.89 µV (p < .05), about a fifth lower. At a single locus the signal decayed with time (r = .56), but the control series could not be analysed. I graded both records **qualifies**, not supports. The claim says *local infusion* and *substantially*. The study gave the drug by a limb-wide route in an animal model, and found a modest reduction. Phentolamine also dilates vessels, so the route of the effect is open. VASO-R009 is marked answered, with that note.
- **Kuan et al. 2002** (SRC-KUAN-2002; VASO-E115 on new claim **VASO-C192**). Botulinum toxin lowered the prevalence of endplate noise at rabbit trigger spots against the untreated opposite muscle. So the electrical nidus depends on acetylcholine at the nerve–muscle junction, in this model.
- **Ge, Fernández-de-las-Peñas & Yue 2011** (SRC-GE-2011; VASO-E116, context on VASO-C192). This review notes that botulinum cannot distinguish ordinary from spindle endplates. Its other statements about papers it cites are treated as discovery, and the papers themselves were read.
- **Zhang et al. 2009** (SRC-ZHANG-2009; VASO-E117 on VASO-C135 and new **VASO-C193**). After a glutamate injection, skin flow rose less over a latent trigger point than over a non-trigger control, and fell at distant sites. Skin temperature did not change. This is the first vascular difference at a trigger point in the ledger that has a matched control injection. It concerns the skin's provoked reflex, not a resting vessel in muscle.
- **Kimura et al. 2009** (SRC-KIMURA-2009; VASO-E118 on VASO-C193). A glutamate injection at a latent point cut limb skin flow as much as a breath-hold did, and combining the two produced no further fall. The abstract names no non-trigger injection. It also reports a skin-*temperature* fall that the Zhang abstract did not find. That disagreement between two abstracts from the same lab is recorded in the limitations.
- **Ge, Fernández-de-las-Peñas & Arendt-Nielsen 2006** (SRC-GE-2006; VASO-E119 on new **VASO-C194**). In 21 shoulder-pain patients, pressure-pain thresholds fell at trigger points and at tender points during "elevated intrathoracic pressure" compared with normal breathing. It is the first instrumented evidence in the ledger that a breath manoeuvre changes a tender point within the breath. The direction is sensitising, and the result is not specific to trigger points.

All three human studies come from one laboratory (Aalborg, Arendt-Nielsen/Ge) and are recorded as one line of work. Both rabbit studies come from Hong's laboratory. All five primaries were read as abstracts only, and every record says so.

## The judgment and the telling

I wrote a new assessment (2026-12-07-operator-211044), so the panel should judge it. The **case verdict stays unresolved**, and **no featured claim changes grade**. What changed:
- The reasoning on VASO-C002, VASO-C020 and VASO-C143.
- The nidus and breath components.
- The conventional account, which now has the cholinergic generator and sympathetic facilitation in it.
- The synthesis and steelman.

Two new claims are featured, each provisionally supported: VASO-C192 (cholinergic generator) and VASO-C194 (breath strain raises tenderness). I read the new records as showing sympathetic *coupling* between breath, vessels and knots, which every account can use. They do not show a latch. Guarding takes them as readily as a vascular hold does. That is why nothing moved up.

The edition (edition-2026-12-07-211044) adds one paragraph to the nidus section and one to the breath question, and trims elsewhere. It went from 2,906 to 2,981 words, under the 3,000 ceiling but above the 2,500 target; a later pass should tighten it. It also takes three September comparison notes:
- the trapezius imaging is said to come from one laboratory at examiner-chosen sites;
- the perforator account is said to absorb a pressure-only release better than the latch does;
- "scar" is glossed as damaged or fibrosed tissue.

It also takes the "admitted evidence" note: that ledger phrase is gone from the header answer.

A new research item, **VASO-R106**, runs the 2006 tenderness test the other way. It asks whether a slow exhale raises thresholds at trigger points more than at matched non-tender sites, with skin Doppler and capnography. It is the cheapest instrumented test of the breath's local reach the case now has, and it sits third in the crux order.

## What I set aside, and what I could not reach

- **Banks et al. 1998** (relaxation lowering nidus EMG) is still unreadable. Europe PMC does not index the Haworth journal (0 hits). I appended a new blocked disposition row with the date. **Hubbard 1996** (the human phentolamine series, and the curare statement) was not retried and remains blocked. The curare-versus-botulinum conflict is therefore still half-quoted; its disposition row says so.
- The full texts of the five abstract-only primaries were not read. Effect sizes, per-animal data, how the chest pressure was raised, and whether the 2006 control point changed are all unseen. A later pass with library access should promote or qualify these records.
- VASO-R012 stays open (Banks, Hubbard).

## Checks

- `check-quotes --fresh`: 7 records, 22 passages, 0 failures.
- `npm test`: 300 passed.
- `npm run build`: passes.

## For the next session

- Full texts of Ge 2006 and Kimura 2009: the manoeuvre, its duration, and the control point's result. These decide how far VASO-C194 and VASO-C193 are site-specific.
- The densification timescale (VASO-R008; Cowman 2015, Stecco 2011) is the other long-blocked rival mechanism.
- An engine note, not acted on: the quote check treats a URL containing `DOI:` in its query string as a bare DOI. Sources that use Europe PMC's search service must use the `EXT_ID:<PMID>` form. A one-line guard in the DOI extraction would prevent the trap. That code (`quotecheck.ts`) is the founder's file, so I only flag it here.
- No instruction-like text was met in any source read.
