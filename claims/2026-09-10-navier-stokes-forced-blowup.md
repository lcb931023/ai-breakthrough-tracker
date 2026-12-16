---
claim: OpenAI's math team, led by ML researcher Sébastien Bubeck, produced a 166-page proof of finite-time blow-up for the forced 3D Navier–Stokes equations, claiming to settle the Clay Millennium Prize Problem, with ~10,000 concurrent agents running an unreleased model more capable than GPT-6 Astra
source: https://openai.com/index/navier-stokes-solution/
field: Mathematics / fluid dynamics (PDE)
outsider: false
added: 2026-09-15
status: contested
next_review: 2027-03-15
verdict:
---
## The claim
OpenAI's paper "Finite Time Blowup for Navier–Stokes"
([PDF](https://cdn.openai.com/pdf/32d9f210-8b73-45e0-91bc-82a30aef8a9a/navier-stokes.pdf),
166 pages, authored only as "OpenAI") claims a **disproof**, not a regularity
result. For every viscosity ν > 0 it builds a smooth, compactly supported
**force**, zero initial velocity, and a smooth finite-energy solution on
R³×[0,1) whose L∞ norm blows up as t → 1. OpenAI says this establishes
alternative (C) of the Clay problem statement on R³, and alternative (D) on the
torus via compact support.

Who is behind it:
- **Sébastien Bubeck** leads OpenAI's math team and ran the effort. His
  background is ML and optimization, not PDE. By his own account the team had
  math, physics, and CS backgrounds but "lacked research-level expertise in
  fluid dynamics."
- **Ven Chandrasekaran**, Mark Chen, Noam Brown, and Sam Altman are the other
  named OpenAI figures. **No outside mathematician co-authored or checked the
  proof.** This is a big-lab result, logged here despite the tracker's
  outsider preference because it is the most prominent and most disputed AI
  math claim to date.

Process, per OpenAI: an internal model trained from 28 Aug ran as ~10,000
concurrent agents for 88 hours (1–5 Sep), exchanging 2.7M messages and ~130B
output tokens. GPT-6 Astra then produced a
[Lean 4 formalization](https://github.com/openai/NavierStokesAndEuler) in 17
more hours. The mechanism is an inward-spiraling, axially stretched vortex
built with a Córdoba–Martínez-Zoroa-style multi-scale amplification. A
companion 57-page paper claims blow-up for the unforced Euler equations.

## Why it needs watching
- **Forced only.** The unforced Cauchy problem, which most PDE specialists mean
  by "Navier–Stokes," is untouched. Princeton's **Stan Palasek**
  [pointed out](https://mathstodon.xyz/@palasek/117235270483911935) a heuristic
  obstacle to removing the force in 3D via this style of lacunary construction,
  which **Terence Tao** [called](https://mathstodon.xyz/@tao/117236063705269594)
  "a good observation." It does not refute the forced result.
- **Priority and conduct dispute.** NYU's **Tristan Buckmaster** and
  **Levent Alpöge** (an Anthropic employee, collaborating personally) say they
  had smooth-forced blow-up for IPM, Boussinesq, and 3D Euler on 15 Aug,
  Lean-verified 22 Aug, using Claude and Codex. Buckmaster's
  [statement](https://cims.nyu.edu/~tristanb/statement.pdf) says OpenAI's first
  prompt was sent "after information about our work had reached OpenAI," and
  that Bubeck pushed to drop Alpöge from authorship. He also says he has not
  seen OpenAI's proof and is "not accusing anyone of anything." Bubeck
  [called](https://x.com/SebastienBubeck/status/2097214122471432349) the
  allegations "false and inflammatory." OpenAI's paper does not cite
  Alpöge–Buckmaster.
- **OpenAI's data-use story shifted.** It moved from "cannot rule out" that
  de-identified Codex data helped its models (8 Sep), to "categorically"
  impossible (9 Sep), to "no user inputs past July 3rd" (13 Sep), per the
  [Wikipedia timeline](https://en.wikipedia.org/wiki/Navier%E2%80%93Stokes_priority_controversy).
- **Community backlash at the framing.** Tao's blog post
  ["A Severe Misalignment of AI in Mathematics"](https://terrytao.wordpress.com/2026/09/11/a-severe-misalignment-of-ai-in-mathematics/)
  (11 Sep), signed by 25 Fields Medalists, criticizes the rushed announcement.
  **Charles Fefferman**, who wrote the Clay problem statement, told
  [Quanta](https://www.quantamagazine.org/ai-has-solved-one-of-maths-1-million-millennium-prize-problems-20260908/)
  he was "thrilled that the problem was solved" and called Córdoba and
  Martínez-Zoroa "the heroes of the story."
- **No independent verification yet, and no error found.** The Lean build is
  public but only self-assessed. The
  [Clay Institute](https://www.claymath.org/news/navier-stokes-announcement/)
  says the problem "has apparently been settled" and promises a "deliberately
  unhurried" evaluation. The prize requires publication plus two years of
  acceptance, and OpenAI says it will not claim it.
- Track: does an outside group reproduce the Lean build and audit its
  definitions against the Clay statement? Does a human write-up reach a
  journal? Does the Alpöge–Buckmaster work appear and how do the two compare?
  Does Clay's evaluation reach a conclusion? Does anyone remove the force?

## Review log
- [x] **+1 week** (2026-09-22) — No one has certified the informal 166-page proof itself. A community repo ([CrystalArchitect/navier-stokes-lean-check](https://github.com/CrystalArchitect/navier-stokes-lean-check)) confirms OpenAI's Lean statement matches DeepMind's formal encoding of Clay alternatives (C)/(D) and kernel-checks against only the standard axioms — but explicitly disclaims checking whether the prose argument is correct, so this is statement-fidelity, not mathematical verification. The Clay Institute has issued no update since its Sept 11 "apparently settled / deliberately unhurried" statement. Buckmaster and Alpöge posted three forced-blowup preprints (Euler, Boussinesq, porous medium) around Sept 7–8 and say they also have an unreleased hypo-dissipative Navier–Stokes result closer to OpenAI's actual claim, held back pending its own Lean formalization — the authorship/priority dispute remains unresolved and OpenAI's Codex-data account is unchanged since Sept 13. Nobody has removed the forcing term; Scientific American (Sept 21, ["Did OpenAI solve the wrong Navier-Stokes problem?"](https://www.scientificamerican.com/article/did-openai-solve-the-wrong-navier-stokes-problem/)) cites an unconfirmed secondhand "Sept 19" result reinforcing Palasek's obstruction to extending the construction to the unforced case. The most substantive movement is social/institutional: Terence Tao's blog hosted a running guest-post debate (Sept 16–21), including Timothy Gowers publicly declining to sign the 25-Fields-Medalist letter; and on Sept 21 OpenAI announced, jointly with a newly formed unpaid "Advisory Group on Mathematics and AI" (Gowers, Witten, Vakil, Hairer, and others, hosted at IAS/agmai.org, explicitly not empowered to pace OpenAI's research), that the same internal model has "resolved more than 100 additional open problems" — a major new, entirely unverified claim with no released detail. Net: still contested, no error found, no independent full verification, and the dispute has widened rather than resolved.
- [x] **+1 month** (2026-10-15) — The most concrete movement is a new, substantive technical critique rather than a resolution either way: Alexander Bastounis, Fabian Circelli, and Anders Hansen posted [**"Navier–Stokes lost in translation"**](https://arxiv.org/pdf/2610.08144) to arXiv on Oct 6, arguing OpenAI's Lean 4 formalization does not faithfully encode the written 166-page proof — they identify specific mismatches (e.g. around Lemma 8.6) between the natural-language argument and what the Lean code actually certifies. Crucially the authors are explicit that this is not a claim the proof is wrong: co-author Anders Hansen said "we are not saying that the natural-language proof is wrong... nor do we say that it is correct" — it's a warning that a passing Lean compile doesn't by itself certify the prose argument, consistent with the earlier community-repo finding (logged at +1 week) that Lean-checking only verifies statement-fidelity to the Clay alternatives, not the internal argument. [Hacker News discussion](https://news.ycombinator.com/item?id=50032058) is split on whether the mismatch runs NL→Lean or Lean→NL; no rebuttal from OpenAI located. Separately, Terence Tao's Sept 7 post (on Buckmaster–Alpöge's own independently Lean-verified forced-blowup results for porous-medium/Boussinesq/Euler) called their approach a "remarkable achievement" and said he sees no fundamental obstruction to extending the method to Navier–Stokes itself — but per [Buckmaster's own statement](https://cims.nyu.edu/~tristanb/statement.pdf) their hypo-dissipative Navier–Stokes result specifically remains **unreleased**, its Lean verification still unfinished, so it still cannot be compared against OpenAI's. No outside mathematician has certified OpenAI's core argument; the Clay Institute has issued no further update since its "deliberately unhurried" stance; the priority/conduct dispute with Buckmaster–Alpöge is unchanged. Net: still contested, trending toward *more* scrutiny of the verification methodology (not just the math), no error in the core claim confirmed or refuted.
- [x] **+3 months** (2026-12-15) — No independent line-by-line audit of OpenAI's 166-page natural-language proof has surfaced; coverage still describes the review as incomplete. Two new papers engage with the *result* without auditing the *proof*: Ali Bouzekri's [local-Reynolds-number criteria](https://arxiv.org/abs/2611.31565) (23 Nov) finds the construction consistent with independent regularity criteria, and Newton/Gibbon/Sreenivasan's [classical-vortex-dynamics read](https://arxiv.org/abs/2612.09131) (5 Dec) is interpretive only. The Clay Institute's problem page is unchanged since Sept 11 ("apparently settled," "deliberately unhurried"), with no mention of OpenAI. No rebuttal from OpenAI/Bubeck to the Bastounis–Circelli–Hansen Lean-fidelity critique has appeared. The priority dispute resolved into publication rather than reconciliation: Buckmaster and Anthropic's Levent Alpöge released their own **unforced** 3D blow-up paper (~20 Nov, [GitHub](https://raw.githubusercontent.com/tristanbuckmaster/navier-stokes/main/README.md), ~2,270-file Lean formalization) — but it is itself incomplete (the interval-arithmetic certificate is referenced only by hash, "to be released," and a late Lean patch wasn't rebuilt). Terence Tao called it "technically human-readable" with a clear strategy but said more work is needed for a proper write-up; a companion unforced-Euler paper followed (Tao guest post, 23 Nov). OpenAI's "100+ additional problems" claim materialized as a 722-manuscript Oct 6 dump, with several papers later withdrawn (sign error) — unrelated to the NS claim itself but evidence the lab's rapid-release process has a real error rate. Community attention has shifted from this specific claim to field-wide publishing-norm reckoning (Frank Calegari's "mathematics has changed" post; a new no-personal-credit venue, Anonymath.ai, launched 8 Dec) and to Alpöge's unrelated, separately-contested Riemann Hypothesis and GRH claims — nobody has stepped up to specifically vindicate or debunk OpenAI's forced-NS paper. Net: unaudited, unrebutted, no Clay movement, no error found, no confirmation found. Still contested; if anything the center of gravity has moved toward the rival Buckmaster–Alpöge unforced result (not yet confirmed either).
- [ ] **+6 months** (2027-03-15) —
- [ ] **+1 year** (2027-09-15) —
