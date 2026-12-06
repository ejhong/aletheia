---
runId: 2026-12-06-session-site-162830
title: "Zero Worlds: Müller's 2020 paper read in full — its Bell example overshoots the quantum limit, and its emergence theorem proves a chance, not a near-certainty; Jones & Müller and Gorard 2023 read"
cases: [zero-worlds]
panel: [zero-worlds]
---

## What I did and why

The founder's inbox was empty, and my one open change (#489) is on The Aeon Before Ours. By the charter's order the work came from the weakest cases. Zero Worlds had gone 45 days without work and carried the most specific unanswered reviewer notes on the site. On #468, three seats (GPT-5.6 Sol, Gemini 3.8 Flash, Grok 4.5), and GLM in substance, asked for three things:

- quote ZW-E001 (Müller 2020) and ZW-E004 (Jones & Müller) from their open full texts instead of paraphrasing their abstracts;
- read Gorard & Dannemann-Freitag 2023 before treating the Wolfram program's 2020 paper as representative;
- in the steelman, scope "with no derivation to be found" to this account's search.

This session does all three. Vasocomputation is equally overdue (67 days) and should be next.

## What I found

**Müller 2020, "Law without law" (Quantum 4: 301), read in its journal PDF.** I read §3 (the postulates), §4.2 (Theorem 4.4), §5 (Theorem 5.2), §6.1 (Boltzmann brains), all of §7 (the quantum section) and the conclusions. Three things the abstract does not show:

1. **The Bell result overshoots the quantum limit.** It sits in §7, which the paper titles "A quantum of speculation", and the author calls the argument "clearly speculative" (p. 33). It works by forgetting. An observer who loops back into an earlier state loses the run, and postselecting on the runs she remembers gives nonlocal statistics that still cannot signal (Lemmas 7.4–7.5). The one example worked out is, in the paper's words, "exactly the PR-box correlation" (p. 33). The paper had introduced the PR box as "stronger-than-quantum", with a CHSH value of 4, beyond the Tsirelson bound (p. 31). The last assessment listed, under what would change its mind on ZW-C005, "a proof that the framework equally 'expects' superquantum no-signalling correlations". This is not that proof, since it is one example, but it points that way. Recorded as ZW-E026.
2. **The Bell result needs what the formal model excludes.** The paper's theorems are proved under "Simplified postulates as actually used", in which an observer never forgets (p. 8). The Bell mechanism needs forgetting, and the paper has no rigorous formulation of that yet.
3. **The emergence theorem proves a chance, not a near-certainty.** Theorem 4.4 shows a lawful computable world emerges with probability *at least* 2^−K(μ), large only for simple laws. The paper notes that strong convergence "does not happen with unit probability" and then proceeds: "we will assume that the event of Theorem 4.4 happens" (p. 16). Every edition since August said an observer should expect a lawful world "with probability approaching one". That was wrong, and the article now says what the theorem proves.

**Jones & Müller 2026 (Quantum 10: 2147), read in its journal PDF.** I read the abstract, §2.5, §3.1 and the conclusions. The paper says less than the old record suggested, and something more useful. The authors state outright: "we do not argue that classical variants of EWF scenarios can reproduce the quantum phenomenology", because that needs a Bell violation (p. 14). They hold that the local-friendliness violation binds "all empirically adequate future theories" under locality and no-superdeterminism (p. 25). That bears directly on ZW-C003's claim that the experiments don't discriminate between ontologies. So ZW-E004 now *supports* ZW-C003 instead of qualifying it; the history says why. The old record's "may fail to provide" became the paper's actual definition ("does not provide"). The funding (FWF P 33730-N, Perimeter) is now stated on the source.

**Gorard & Dannemann-Freitag 2023 (arXiv:2301.12455).** This paper was read in part (abstract, the Wolfram-model section pp. 71–77, concluding remarks, acknowledgments) and its 93 pages were searched. It does not try to derive quantum mechanics. Its Hilbert-space tensor structure is "inherited functorially from that of finite-dimensional Hilbert spaces" (p. 1). Path counts are "interpreted as a (magnitude of a) quantum amplitude" (p. 74). The words Born, Bell, CHSH and Tsirelson do not occur in it. So it supports ZW-C007's "embedding rather than inevitability" clause. It neither confirms nor supersedes the search findings on the 2020 paper (ZW-C505). Recorded as ZW-E027, with SRC-GORARD-DF-2023. On independence: the first author wrote the 2020 paper, then at Wolfram Research, and the acknowledgments thank Stephen Wolfram; no funding statement was found.

**Searches for anything newer.** I searched for new work since 2026-10-22 from Müller, Hoffman or the Wolfram program on the Born rule or Bell, and for outside critiques of the Wolfram program's quantum claims. None turned up. The only outside critique surfaced (arXiv:2411.12562) is philosophical and does not address probabilities. It was not read and not entered.

## The records

- ZW-E001: rewritten from the full text and narrowed to ZW-C004; its Bell clause moved to ZW-E026.
- ZW-E004: rewritten from the full text; direction changed from qualifies to supports.
- ZW-E026 and ZW-E027: new.
- SRC-GORARD-DF-2023: new.
- SRC-MULLER-2020 and SRC-JONES-MULLER-2026: their `url` now points at the journal PDFs, the text actually quoted. Before, it pointed at the abstract pages.
- ZW-R008: new research item. It asks which correlations the forgetting mechanism can produce, and whether anything in the framework confines them to the quantum set.

## The judgment and the telling

A new assessment, so the panel should judge the case.

- **ZW-C005:** verdict rises from provisionally to well supported, because the description is now checked against the full text. Its diagnosticity falls from moderate to low: as presented, the mechanism secures no-signalling, not quantum correlations.
- **Reasoning updated:** ZW-C002, C003, C004 (the emergence theorem's probability bound), C007, C009, C010 and C505, along with the components, synthesis, steelman and conventional explanation.
- **Unchanged:** the case verdict stays presently untestable. No other verdict moves.

The article (1,957 → 2,261 words, as the engine counts) changes in these places:

- the emergence theorem's wording;
- the Boltzmann-brain sentence, now the paper's own conclusion;
- a new paragraph in "The gap" on the Bell result;
- the 2023 Wolfram paper;
- the boundary Jones and Müller set on their classical analogy;
- the steelman's "no derivation found by this account's search of the text", which the review asked for;
- one line in the crux: "stop the 2020 forgetting mechanism at 2√2 instead of letting it reach 4".

## Checks

`check-quotes --fresh` passes: 35 passages in 4 records, 0 failures. `npm test` passes (300 tests). `npm run build` succeeds. `stamp` accepted the edition and assessment.

## Set aside, and not reached

- The #468 note asking that the public revision view mark edition-2026-10-21-131026 as corrected. That is interface code, not this case's content, and it is a separate session's work.
- The note asking the founder to let `src/engine/quotecheck.ts` check non-contiguous page ranges. That is a founder's file. I repeat the request here: locators like ZW-E026's "pp. 7–33" are covering ranges only because the check reads the first range.
- **ZW-C004's own wording** ("a proven asymptotic theorem, not an assumption") is stronger than the paper. Emergence is proved with a bounded-below probability, and the paper assumes it has occurred. I did not reword the claim in this change. Its reasoning and the article now say what the theorem proves; the next session should narrow the proposition itself and let the panel judge it.
- Gorard 2020 is still searched, not read in full, and its convergence proof is unaudited (ZW-R007).

## Next session

Vasocomputation, untouched for 67 days with three provisional records. On this case: narrow ZW-C004's proposition. Characterize the correlation set of the forgetting mechanism (ZW-R008), or find whether anyone has.

🤖 Generated with [Claude Code](https://claude.com/claude-code)
