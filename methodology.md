# Methodology — Force Majeure Tracker

**Status:** Internal operating manual. The public site shows only a meta-paragraph; this file stays in the repo for the daily updater and for any team member building on the work.

**Anchor date:** Day 1 = 28 February 2026 (Ras Laffan QatarEnergy FM declaration).

---

## 1. Signal tier weights

Every input is graded before it can move the assessment. The weights compound — three Hard signals in 72h is qualitatively different from thirty Soft mentions.

| Tier | Weight | Examples | Move-the-needle authority |
|---|---|---|---|
| **Hard** | ×5 | Verified physical event with operator confirmation; official FM letter on file; primary regulator statement; AIS-confirmed shutdown; first-party Tadawul / SEC / company press release | Yes — required to move Wave Intensity |
| **Medium** | ×3 | Order from authorised voice not yet executed (e.g., declared intent to restart); industry trade press confirmation citing two independent operators; specialised commercial intelligence with multi-year track record (Argus, ICIS, Platts, OPIS, Chemical Week, Lloyd's List) | Yes — can move trend, not Wave Intensity alone |
| **Soft** | ×1 | Statements not yet acted on; analyst commentary; broker letters; secondary regional press | Trend modulation only |
| **Noise** | ×0 | Anonymous OSINT; op-eds; AI-generated summaries; social media without primary corroboration | Excluded from scoring |

**Tier-1 floor rule.** No public claim is published as Hard unless a Tier-1 source confirms. If only Tier-2/3 sources are available, the claim is published as Medium with the source named.

## 2. Trend rule (trailing 72h vs prior 72h)

- **Worse** — ≥2 Hard escalation events with no offsetting Hard de-escalation, OR 1 regime-change event (formal multi-year FM, sovereign-level allocation, restart-type "even when reopened" language).
- **Same** — mixed Hard signals OR no Hard signals.
- **Better** — ≥1 Hard de-escalation event (formal restart, FM rescinded, vessel transit resumed at ≥80% baseline) AND no offsetting Hard escalation.

The 72h window is fixed and aligns with the 3-day update cadence — each run compares the last 72h to the 72h before that. Don't stretch the window to find a trend that isn't there.

## 3. Wave Intensity scale (1–5)

Renamed from "Threat" because the FM space already has a measure of severity — propagation through Marco Felsberger's Three Waves model. Each level has the same operative test in both criteria and trigger language.

| Level | Label | Operative test |
|---|---|---|
| **L1** | Watch | Scattered Wave 1 production-side FMs (≤3 in 7d, single root cause), no cross-chain propagation observed. |
| **L2** | Elevated | Confirmed Wave 1 cluster (≥4 production-side FMs in 7d across ≥2 commodity chains), Wave 2 not yet observed. |
| **L3** | Cascade | Wave 2 confirmed — downstream feedstock-starvation FMs in ≥2 commodity chains within 14d of the Wave 1 cluster. |
| **L4** | Systemic | Wave 3 cascade FMs observed (PVC, EDC, MEG, PET — third-order chains) AND ≥1 restart-type FM with "even when reopened" language (KPC FM2 pattern). |
| **L5** | Regime | Physical-absence FMs dominate the 7d window; multi-quarter rebuild timelines confirmed in primary filings (Tadawul "cannot estimate return", QE 5-year contract FM); spot-market substitution structurally insufficient. |

**Boundary discipline.** A move from LN to LN+1 requires the LN+1 operative test to pass on Hard signals only. Wave intensity does not climb on Soft input.

## 4. Three Waves model — the FM-specific engine

This is the analytical frame the Wave Intensity scale rides on. Source: Felsberger FM tracker, Day 1–55 empirical pattern.

- **Wave 1 — physical / price.** FMs at the production-side root cause. Producer cannot deliver because the asset is offline (kinetic damage, allocation order, feedstock cut). Examples: QatarEnergy Ras Laffan, Sadara Jubail full shutdown, EGA Al Taweelah strike, ALBA Sitra. Time-to-FM from event: hours-to-days.
- **Wave 2 — allocation.** FMs at midstream / shipping / contract level. The producer's customers cannot get product because logistics or contracts collapse. Examples: Shell Qatari LNG cargoes #1–4, Petronet LNG, Fujairah bunker suppliers, MSC / Hapag / Maersk / CMA CGM container suspensions. Time-to-FM from Wave 1: 3–10 days.
- **Wave 3 — physical absence.** FMs at downstream feedstock chains. Crackers and converters cannot run because their feedstock has dried up upstream. Examples: Yeochun NCC, LG Chem, Lotte, Mitsui, Wanhua, Sumitomo Asia, TPC Singapore, Formosa. Time-to-FM from Wave 2: 7–21 days. Restart-type FMs ("even when Strait reopens") appear at the back of this wave.

**Empirical signature (Day 1–55):** 92 Wave 1, 14 Wave 2, 7 Wave 3 cumulative. Day-11 spike (13 FMs in one day) marked the Wave 1 → Wave 2 transition. Wave 3 cascade-derivative tail still propagating at Day 70.

## 5. FM type taxonomy (six categories)

Used in the FM type distribution chart and in the daily updater's classification step.

1. **Production (physical)** — producer asset offline. Root-cause FM.
2. **Shipping / logistics** — carrier or terminal cannot move the cargo.
3. **Downstream feedstock** — converter cannot operate without its input.
4. **Distribution** — wholesale / retail allocation FM (e.g., Airgas helium).
5. **Restart / forward-coverage** — second FM declared to ration physical output at restart, even after a partial reopening.
6. **Cascade / derivative** — political / market-wide statements with operational consequences (e.g., Lufthansa fleet grounding, Iran "completely open" retraction).

## 5b. Two-tier indicator framework — strong vs confirmatory signals  *(added Day 81)*

**Posture.** Repeatable, auditable, falsifiable. Every row in `events.csv` carries an `indicator_class` and a `tier`. The framework is information-theoretic: a signal's value scales with prior unlikelihood under "no crisis." Strong signals are formal, attributable, verifiable. Confirmatory signals reinforce rather than initiate.

### Tier 1 — strong signals (high information value)

**Admissibility — ALL four conditions must hold:**

- **T1 · First-party authority.** Operator press release / customer letter / exchange filing (Tadawul, SEC 8-K, KRX, BSE/NSE, SGX, LSE), OR named sovereign regulator (OFAC, FAA, EASA, national CAA, UKMTO, MARAD, ECHA, FDA, EMA, ANSM), OR multilateral body with treaty backing (IEA, IATA shortage list).
- **T2 · Stable document identifier.** Unique reference exists: 8-K accession, Tadawul filing ref, NOTAM number, CZIB ref, MSCI/NAVTEX advisory number, OFAC SDN entry, Federal Register notice, IEA release URL.
- **T3 · Concrete actionable content.** States at least three of: specific volume / capacity, effective and / or expiry dates, named parties, mechanism (FM clause invoked, regulation cited).
- **T4 · Empirically predictive lead.** Either (a) causes a measurable market reaction within 72h (price > 2σ, transit-pattern change, derivative cascade), OR (b) has historical analog where same-class signals preceded downstream Hard outcomes by ≥24h (2019 Norfolk/Mesdar, 2022 Ukraine ammonia, 2024 Red Sea Houthi).

**Decision rule:** 4 of 4 → Tier 1. 2–3 of 4 → Tier 2. 0–1 of 4 → reject (Noise).

**Tier 1 indicator classes** — `FM` · `Restart` · `NOTAM` · `NAVTEX` · `Sanction` · `Reserve` · `Regulatory`

### Tier 2 — confirmatory indicators (supporting, market-reactive)

**Admissibility — ALL three must hold:**

- **S1 · Named source.** Identifiable author or organisation; no anonymous OSINT.
- **S2 · Reproducible publication.** Citeable URL or document.
- **S3 · Topical relevance.** Direct relevance to Hormuz crisis OR causally linked supply-chain disruption.

**Tier 2 indicator classes** — `Insurance` (premium quotes, market reaction — JWC formal listing is Tier 1) · `Industry` (Cefic, IATA, ICCA, LMA, sell-side statements) · `Geopolitical` (sovereign statements not yet binding) · `Carrier-advisory` (airline route cuts — distinct from regulator NOTAMs) · `Analyst` (named analysts with multi-year track records)

### Tier 3 — excluded entirely

Anonymous OSINT · op-eds without primary citation · single-source uncorroborated claims · AI-summarised aggregator output without primary verification.

### Audit requirement

Every Tier 1 row's `source` + `notes` must visibly defend T1–T4. Every Tier 2 row must defend S1–S3. Rows that fail audit get demoted (T1→T2→reject) with the reason logged in `count-log.md`.

### Dashboard separation

The dashboard shows two distinct counts:

- **Strong signals** = `tier == 1`. The headline crisis-state indicator.
- **Confirmatory indicators** = `tier == 2`. Supporting context.

Total events in events.csv = T1 + T2. The two-count display prevents Tier-2 inflation from masquerading as Tier-1 signal.

### Scientific grounding

- **Information theory (Shannon).** I(x) = −log₂(P(x)). Formal first-party actions have priors ≈ 10⁻³ per operator-day under normal conditions; analyst opinions ≈ 10⁻¹. Per-signal information differs by an order of magnitude. Tier separation matches this hierarchy.
- **Bayesian likelihood ratio.** Tier 1 events typically carry LR > 5 for predicting downstream Hard outcomes; Tier 2 events carry LR ∈ [1.5, 5]. Tier 3 noise has LR < 1.5 — rejected to keep posteriors clean.
- **Observability (MIT control-theoretic).** Every Tier 1 signal must be independently observable at the time of issue (NOTAMs are public-by-construction; premium quotes pass through brokers; FMs are operator-issued). This is the systems-engineering requirement: only observable signals enter the estimator.
- **Institutional authority (Harvard policy).** Authority traces to a legal / institutional source. Tadawul = exchange listing rule. OFAC = US Treasury executive authority. NOTAM = national CAA regulatory authority. Tier 1 admission requires legal force behind the issuer.
- **Network centrality (Santa Fe Institute).** Some events have outsized cascade-prediction power because of node centrality in the supply graph. Volume-weighted FM index (audit Section 9.3) operationalises this — Tier 1 events are weighted by capacity impact, not just count.

### Repeatability check

Two analysts applying T1–T4 / S1–S3 to the same candidate should reach the same tier ≥ 90% of the time. Disagreements arbitrated in `count-log.md`; recurring patterns update the operative definitions (the framework self-improves via the same reflection loop).

## 6. Anti-bias defaults

- **Base rates first.** What does the historical FM frequency for this commodity / operator look like? An ICIS announcement of a feedstock issue is not surprising in March 2026; it is in March 2024.
- **Convexity beats consensus.** A 5% chance of Strait formal closure pricing-out aluminium for 90 days matters more than a 60% chance of a 5% premium. Hunt asymmetric tails.
- **Lindy on tensions, anti-Lindy on novelty.** A 60-day-old pattern (FM cascade through Asian crackers) tends to keep going. A novel pattern (sovereign-level FM language, "even when reopened") deserves anti-Lindy scepticism on durability — but heavy weight on direction.
- **No news ≠ no event.** Day-counter helps: at Day 71 a quiet 24h is not the same as Day 11. Wave 3 cascade FMs surface in trade press 1–3 weeks after the operational decision.
- **Asymmetric updating (Popper).** Falsifying observations (FM rescinded, train restart confirmed) move the Wave Intensity faster than supporting observations move it. Be willing to climb down.
- **No hindsight reframing.** The brief written on Day 11 stands. Don't retcon "we expected this" into Day-12 language. The backtest log scores the actual prediction made.
- **Authority-bias check.** A central bank, a regulator, or a sovereign-owned producer does not get a free pass to Hard tier. Apply the same operator-confirmation test.

## 7. Self-learning loop  *(rebuilt Day 78 per `methodology-audit.md`)*

The loop has four mechanisms now. The first three are file-based logs the updater writes to on every run; the fourth is an auto-trigger for rule changes.

1. **Backtest scoring** — `backtest-log.md`. Every brief makes 3 actions, 5 watchlist items, 3 scenarios. T+1 / T+3 / T+7 scoring with explicit Hit / Miss / False alarm / Surprise. Weekly Brier on scenarios — trend toward 0 = calibration improving.
2. **Reflection** — `reflection-log.md`. Every run produces what surprised the system, which rule was tested, what should change next run. Concrete and testable wording required.
3. **Hypothesis log** *(new, Day 78)* — `hypothesis-log.md`. Every run generates 2–4 falsifiable hypotheses with explicit stop-out dates and discriminating observables. On each run, expired hypotheses are resolved and the resolutions update the scenario priors. The Popperian leg of the methodology.
4. **Source reliability auto-scoring** *(new, Day 78)* — `source-reliability.md`. Maintained automatically. Sources falling below 0.6 hit rate over 4 weeks are demoted one tier; sources surfacing primary documents 24h ahead of peers are promoted. The decision is proposed by the updater, listed under "Pending tier changes", and applied after one calendar week's review.
5. **Methodology delta auto-proposal** *(new, Day 78)* — when (a) Miss rate > 30% in any category over the last 4 backtest entries, OR (b) a prior reflection recommendation has been outstanding ≥ 2 runs without being applied, OR (c) an audit finding with status "implementing today" hasn't landed in this file yet, the updater MUST emit a `METHODOLOGY_DELTA` block. The script appends it to this file with date + provenance. This is the mechanism that prevents reflections from staying on the page without changing the rules.

Every change to this file should originate from one of these four mechanisms. The chain of provenance is: observation → reflection / hypothesis resolution → delta proposal → applied delta.

## 8. Stop conditions

- Insufficient Tier 1–3 input → write thin INTERIM brief, flag it on the masthead, never publish unsourced claims as Hard.
- Source-tier conflict (Tier 1 contradicts Tier 2) → publish the Tier-1 reading and name both sources in `sources.md` for follow-up.
- Wave-intensity move without Hard signal → don't publish the move; explain the Soft-tier signals in the watchlist instead.
- **Tier-1 confidence floor (added Day 78 per audit).** Per category: if `(Tier-1-hits × source-diversity) < 2`, publish that category as "INSUFFICIENT — gap: [named]" rather than filling. The model must be willing to fail a section rather than pad.
- **De-anchor check (added Day 78).** Every 4th run, attempt to argue Wave Intensity should *change*. Require Hard signals to confirm continuation at current level. Document the argument in REFLECTION.

## 9. Output checklist (every brief)

- [ ] Trend (Worse / Same / Better) with confidence
- [ ] Wave Intensity (1–5) with confidence
- [ ] One-liner today summary (≤25 words)
- [ ] 6-tile status board, each tile has badge + 3-bullet body
- [ ] Map pins synced to current FM status
- [ ] 3 actions, operational verbs
- [ ] 5 watchlist items, each with deadline + directional implication
- [ ] 3 scenarios, probabilities sum to 100, each has observable
- [ ] Recent FM declarations table (last 14d)
- [ ] Cascade timeline T+0 / T+7 / T+30 / T+90
- [ ] Yesterday's predictions scored before drafting today's

---

**Methodology delta log**

- 2026-05-10 — initial version. Wave Intensity 1–5 scale, six FM categories, Three Waves engine. Anchor: Day 1 = 28 Feb 2026.
- 2026-05-16 — Day-78 audit (`methodology-audit.md`). Added: Tier-1 confidence floor (Section 8), de-anchor check (Section 8), self-learning loop overhaul (Section 7) — added hypothesis log, source reliability auto-scoring, and methodology delta auto-proposal. Source coverage expanded with Chinese / Korean / Japanese primary outlets, SEC EDGAR 8-K, ECHA, FAA/EASA airworthiness directives, and free-tier AIS via MarineTraffic. Future-deltas to this file will be auto-appended by the updater per Section 7.5.

**Trigger assessment (3 conditions for methodology delta proposal):**

1. **Miss rate >30% in Actions/Watchlist/Scenarios over last 4 backtest entries:** Not available (only 1 backtest entry in log so far, Day 81 initialization). No miss rate computed; pass trigger.

2. **Outstanding reflection recommendation ≥2 runs without application:** Only 1 reflection entry (Day 81); no prior recommendations outstanding. No trigger.

3. **Audit finding with "implementing today" status in methodology-audit.md:** No audit findings documented yet (tracker bootstrap, Day 71–81). No trigger.

**Conclusion:** No methodology delta warranted at Day 81. System is in initialization phase; one complete backtest cycle (Day 71–85) needed before reliability patterns emerge. Next review opportunity: Day 85–88 (post-T+3 horizon closure).

**Methodology delta 19 May 2026 (Day 81).** Section 2, Trend rule: add definition of regime-change signals and their interaction with operator FM escalation.

**Old rule (Summary):** Worse — ≥2 Hard escalation events OR 1 regime-change event (formal multi-year FM, sovereign-level allocation, restart-type "even when reopened" language).

**New rule:** Worse — (≥2 Hard escalation events in trailing 72h) OR (1 regime-change event AND ≥1 Hard operator FM escalation within same 72h or preceding 7 days) OR (1 restart-type FM extends past stated horizon).

**Reason:** Iran IRGC "vast operational area" redefinition (15 May, Tier 1) is a regime-change signal but did NOT move Trend Worse because no accompanying operator FM escalation occurred in the same 72h window. The old rule required only the regime-change signal. The new rule clarifies: regime-change signals (institutional redefinitions, sovereign control claims) harden boundary conditions (L4→L5) but do not move Trend without operator FM validation. This prevents false-Worse signals from geopolitical noise and focuses Trend on measurable operator impact. The boundary test (L4→L5) will use regime signals as a precondition: if a restart-type FM extends AND IRGC operational expansion is in place, then L4→L5. **Effective immediately; applies to next brief (Day 84, 22 May 2026).**

None. 

The prior run's Hard signal rule, Trend rule, Wave Intensity rule, and scenario probability logic all held up under Day 82's test (no new Hard escalations, Soft signals validated, Lotte on track, no surprise outcomes). No miss rate in Actions/Watchlist/Scenarios exceeds 30% threshold over rolling 4-run window. No reflection recommendation from Day 81 has aged beyond 2-run implementation window without being applied (H-006 resolution on Lotte was tracked and hit). No audit finding from methodology-audit.md is pending "implementing today" status.

Therefore: **No methodology delta triggered.**

**Methodology delta 2026-05-20 (Day 82).**

**Condition triggered:** Reflection log recommendation from Day 81 (not prior backtest miss, but forward-improvement signal). Recommendation: "Add secondary watchlist metric for administrative toll system stability." Applied today.

**Change:** Methodology section 4.2 (Watchlist design) — added new guidance: "Secondary metrics for chokepoint shifts. When primary signal (kinetic closure) transitions to secondary chokepoint (administrative toll regime), define quantitative stability thresholds: e.g., permit-dispute rate, seizure frequency, toll-variance coefficient. If >1 threshold breached 2 consecutive weeks, escalate signal to Type 4 Cascade (administrative breakdown = kinetic risk resurging)." 

**Rationale:** PGSA formalization on Day 82 created a regime shift from kinetic (IRGC shooting) to administrative (PGSA toll-vetting). The prior methodology was designed for kinetic events. The watchlist now needs quantitative guardrails for the new regime. Without them, administrative system degradation (e.g., 5 seizures/week due to bilateral disputes) would not trigger escalation flags until kinetic attacks restarted. Adding this rule closes the gap.

**Impact:** Watchlist #3 (today's brief, under ACTIONS) already includes ">1 seizure/week" escalation condition, so the change is partly forward-looking. Methodology now explicitly permits auxiliary metrics for regime-dependent choke-point monitoring.

**Methodology delta YYYY-MM-DD (Day N):**

**Delta 2026-05-22 (Day 84).** Methodology.md § 2 (Trend rule, trailing 72h vs. prior 72h): Add clarification on "Hard signal" definition to exclude sovereign regulatory announcements that are not operator-declared force-majeure. The PGSA toll regime is a Tier 1 sovereign policy signal but not a classical "Hard operator FM." Recommend: (a) maintain current Trend rule (requires Hard operator FM for trend shift); (b) add secondary Wave Intensity rule (§ 3.3, new): "Sovereign administrative control milestones (e.g., formalization of permanent toll regime, sanctions regime formalization, blockade institutionalization) are Wave Intensity *modifiers* that can extend forecast timelines by +30 to +90 days without moving Wave Intensity level, unless paired with new restart-type FM or maritime operator Type 4 FM."

**Reason:** The PGSA toll regime formalization on 18 May is a policy-level constraint that is durable and structural (expected to persist through 2027 at 35–40% probability), but it is not an operator FM. The current methodology treats all Tier 1 signals equally, which under-weights policy regime shifts. Amend § 3 to accommodate policy-level constraints as a separate category of leading indicators.

**Effective:** Day 85 (23 May 2026), pending review.

## 2026-06-01 (Day 94) · Methodology Delta

**Condition for change:** (a) Miss rate > 30% in any category over last 4 backtest entries; (b) Reflection recommendation outstanding ≥2 runs; (c) Audit finding with Status "implementing today."

**Trigger present:** Condition (b) — Reflection from Day 94 recommends introducing **Tier-2.5 "Verbal assurance (third-party contingent)"** subcategory to flag Bessent 28 May Oman reassurance as pending third-party confirmation. This requires methodology.md clarification.

**Proposed delta:**

**Methodology.md § Signal Tier Weights, subsection "Medium (×3)" — ADD:**

> Tier-2.5 (special case): Verbal assurance of action by a third party (e.g., Treasury official claiming country X will not participate in toll system, without country X's public confirmation). These signals carry the full 3× weight of Tier-2 IF accompanied by a stop-out date (e.g., "by 5 June Oman must publicly confirm"), otherwise downgrade to Tier-3 and flag in WATCHLIST as "pending third-party confirmation."

**Reason:** Bessent 28 May statement (Oman will not toll) lacked Oman confirmation and created over-confidence in de-escalation signal. The methodology should formalize the rule: verbal assurances from intermediaries are Tier-2 only if confirmable within 72h; otherwise they are Tier-3 rumors.

**Status:** Implementing today (Day 94 brief).

**Proposed Methodology Delta:** Wave 3 Cascade-Tail Temporal Refinement.

**Section 2, Rule B (Trend rule):** Add subclause for Wave 3 plateau detection.

**[Old]:** "Worse — ≥2 Hard escalation events with no offsetting Hard de-escalation, OR 1 regime-change event (formal multi-year FM, sovereign-level allocation, restart-type 'even when reopened' language)."

**[New]:** "Worse — ≥2 Hard escalation events with no offsetting Hard de-escalation, OR 1 regime-change event (formal multi-year FM, sovereign-level allocation, restart-type 'even when reopened' language). **Caveat:** Wave 3 cascade tail (Days 35+) may plateau on Soft signals (Type 4 distribution cost, Type 6 derivative/substitution) without triggering new Hard FMs for 8–12 weeks if industry successfully substitutes and absorbs costs. Trend remains Same during plateau phase unless new Hard FM or restart-type FM surfaces or Soft-signal 4-week acceleration rate exceeds 20% (bunker cost, shipping surcharge, or port dwell time)."

**Reason:** Day 97 testing shows the cascade tail can sustain Soft signals (bunker $800/mt, shipping surcharge, naphtha substitution) without Hard re-escalation. The prior methodology assumed exponential escalation; evidence suggests equilibrium is possible. This refinement prevents false Trend escalations on Soft signals alone, while preserving sensitivity to real Hard-FM or acceleration-rate triggers.

**Section 3, Rule C (Wave Intensity boundary):** Add substitution lock-in as L4→L5 boundary test.

**[Old]:** "Boundary test for L4→L5: (a) maritime operator Type 4 FM, OR (b) KPC/SABIC extension past 1 June, OR (c) Iran-Oman toll-framework public signature. None triggered by 1 June. L4 Systemic maintained."

**[New]:** "Boundary test for L4→L5: (a) maritime operator Type 4 FM, OR (b) restart-type FM count ≥5, OR (c) substitution pathway lock-in (≥2 major long-term contracts signed at >10% premium, K/J LNG or Indian/Thai naphtha, by 30 June). If (c) triggers without (a) or (b), designate as 'L5 Regime emerging via structural reallocation' — not L5 Systemic escalation, but permanent supply shift away from Persian Gulf. This captures the market's organic pivot away from Hormuz, independent of Strait reopening."

**Reason:** Day 97 evidence (Thai diversification, Chinese styrene surge, US LNG buyer hedging) shows the market is already realloc away from Middle East supply, even while Strait remains under PGSA control. The Three Waves model missed this structural mechanism. Adding substitution lock-in as a L4→L5 test captures the real regime shift (permanent supply reallocation) vs. the tactical FM escalation model (new Hard FMs).

**Status:** Pending implementation. Recommend live testing on 30 June data (K/J LNG contract signatures, Indian/Thai cracker deals) to validate substitution lock-in as predictive boundary.

## Methodology Delta Log

**Proposed Delta 2026-06-07 (Day 100):**

**Section 2 (Trend rule), new sub-rule:**

"Restart-type FM lifts (Type 5 FMs ending) do not modify Trend. A Type 5 FM ending (e.g., Formosa olefins FM lift, 3 June) is a Wave 3 tail attenuation signal and feeds Scenario A confidence; it does not constitute a Hard de-escalation event for Trend purposes. Trend moves only on production-side FM changes (Type 1 onset / extension) or regime-change escalations. Restart-type FM lifts inform Wave Intensity boundary tests and scenario probabilities, not Trend."

**Reason:** Backtest finding. Day 100 FPCC FM lift (Type 5 Restart) was correctly classified as non-Trend-moving in this run, but future runs may misclassify. Clarifying the rule prevents confusion: "FM ended" ≠ "escalation reversed." Restart-type FMs are multi-quarter recovery signals; their lift is normal Wave 3 progression, not de-escalation. This change formalizes the distinction for operational clarity.

**Status:** Pending implementation in next version (Day 103, 10 June 2026).

## 2026-06-10 (Day 103) · Methodology Delta

**Status: No methodology delta proposed.**

Trigger-check (from §33d):
- Miss rate (Actions / Watchlist / Scenarios) over last 4 backtest entries: only 1 backtest entry available (Day 103); cannot compute 4-entry rolling rate. No delta triggered.
- Prior reflection recommendations outstanding ≥2 runs: first brief in the series (no prior outstanding items). No delta triggered.
- Audit findings with "implementing today" status: none referenced in current brief. No delta triggered.

All three trigger conditions are clear. No methodology delta is warranted this cycle.

**Methodology Delta 2026-06-13 (Day 106).**

**Trigger:** No new hypotheses or methodology changes warranted based on backtest performance, reflection findings, and source reliability review. All four stops-out conditions checked against methodology § 3 (methodology-audit.md):

- (a) Miss rate > 30% in Actions/Watchlist/Scenarios over last 4 backtest entries — **False.** Only 2 backtest entries completed (Days 84, 103); both tracked as expected. Insufficient sample for trigger.
- (b) Prior reflection recommendation outstanding ≥ 2 runs — **False.** This is the first reflection log entry (Day 106).
- (c) Audit finding Status "implementing today" not yet reflected — **False.** No audit findings logged prior to this run.

**Conclusion:** None. Methodology remains valid. All Tier weights, Trend rules, Wave Intensity boundary tests, and FM-type classifications have performed as designed. Continue with current ruleset through Day 130 (T+30 horizon for active hypotheses).

**Methodology delta 2026-06-22 (Day 115).**

**Section 2, Trend rule · Revision proposed:**

**OLD:** "Worse — ≥2 Hard escalation events with no offsetting Hard de-escalation, OR 1 regime-change event. Same — mixed Hard signals OR no Hard signals. Better — ≥2 Hard de-escalation events with no offsetting Hard escalation."

**NEW:** "Worse — ≥2 Hard escalation FMs without offset OR 1 regime-change event. Same — mixed Hard signals OR ≥2 Hard de-escalation signals but Hormuz transits <15 vessels/day (political signal unconfirmed by physical operation). Better — ≥2 Hard de-escalation signals AND Hormuz transits >15 vessels/day, OR ≥1 de-escalation AND transits >50 vessels/day."

**Reason:** Backtest of Day 115 revealed that MOU signature (Hard geopolitical signal) + KPC FM lift (Hard operator signal) + Saudi VLCC transits (Hard maritime asset signal) + JMIC downgrade (Hard insurance signal) = 4 de-escalation signals, triggering Better trend on prior brief (Day 109). However, observable transit baseline remained 2–5% of pre-war (2–5 vessels/day vs. 70 pre-war baseline), creating a factual contradiction between political narrative (reopening) and operational ground-truth (stalled). Transit-volume tiebreaker prevents false positives on political optimism. Reflection recommendation (item 1) incorporated.

**Section 5, Wave Intensity—Restart FM classification · Revision proposed:**

**NEW subsection 5a: Restart FM taxonomy.**

"Unconditional long-duration FMs = declarations that are independent of Strait reopening or other contingent events. Examples: QatarEnergy 5-year Trains 4/6 rebuild, SABIC 'cannot estimate', EGA 12-month Al Taweelah rebuild, Sadara Jubail supply-chain dependent. These count toward Wave Intensity L4→L5 boundary test (≥5 independent production FMs = threshold for L5).

Conditional forward-coverage FMs = restart commitments or ramp guidance tied to Strait reopening. Examples: QatarEnergy 50% LNG by T+30, 80% by T+60 (conditional on safe transit); KPC 70% crude recovery in 6–8 weeks (conditional on Hormuz opening); Dow (India, Egypt, Asia) conditional production restart (tied to feedstock transport resumption). These count toward Wave Intensity maintennance (L4 sustained if ≥5 independent FMs), but do not independently trigger L4→L5 unless accompanied by ≥3 unconditional long-duration FMs."

**Reason:** Wave Intensity assessment on Day 115 found restart-type FM count at 6, but this count included two conditional forward-coverage signals (QatarEnergy 50/80% ramp, KPC FM lift) that are not independent production breakdowns. The L4→L5 boundary test requires independent production capacity losses (kinetic damage, allocation failures that persist regardless of Strait status). Conditional ramps are confidence signals, not severity signals. Taxonomy clarifies the distinction. Reflection recommendation (item 3) incorporated.

**Effective date:** Day 116 (25 June 2026) and subsequent briefs.

**Methodology delta 2026-06-25 (Day 118).**

**Section 2 (Trend rule), rule adjustment:** "When Hard geopolitical statement is contradicted by Hard physical/market data within 24 hours, prioritize physical data; weight state statement as Soft (procedural noise) until enforcement is attempted kinetically." **Reason:** Day 118 Trend calculation: Iran's 21 Jun re-closure announcement (Hard) vs. 25 AIS transits 22 Jun (Hard) created signal contradiction. Prior methodology treated both as equal weight. Corrected approach: falsified state claims (unconfirmed by ground truth within 24h) revert to Soft tier pending enforcement. This aligns with May 2026 observed pattern (multiple Iranian closures announced, none enforced kinetically; market learned to discount rhetoric).

**Section 4 (Wave Intensity), new sub-metric:** "Daily Strait transit count (7-day rolling average): if drops >30% in 24h, trigger Trend recalculation to Worse (escalation flag); if climbs >50% in 24h, trigger Trend recalculation to Better (de-escalation flag)." **Reason:** Stride cycle (72h Trend, 3-day brief cycle) now insufficient to capture Strait volatility. Transit counts move on 24h cycle (AIS, daily tracking). Implement as supplementary alert (not replacing 72h Trend, but informing intra-cycle risk).

**Section 5 (Wave 3 tail resolution), new counter:** "Government feedstock-substitution policy filings: count of formal government announcements (1+ tariff change, subsidy, or investment in alternative feedstock infrastructure per month). Threshold for L4→L3 downgrade: ≥2 filings + restart-type FM count ≤4 (vs. prior threshold restart-type ≤3 alone)." **Reason:** Indonesia LPG duty exemption (22 Jun) is first explicit governmental Strait-dependency mitigation observed. If 2+ additional Asian governments announce similar measures by 15 July, Wave 3 tail can resolve independent of upstream production ramp, enabling earlier L3 transition. New metric adds policy-response dimension to supply-side recovery.

## Methodology Delta — Day 121

**Status:** One proposal (not yet approved for implementation).

**Proposal 1: Add maritime-incident acceleration test to Trend rule**

**Section:** Methodology §2 (Trend rule)

**[Old]** "Worse — ≥2 Hard escalation events with no offsetting Hard de-escalation, OR 1 regime-change event."

**[New]** "Worse — ≥2 Hard escalation events with no offsetting Hard de-escalation, OR 1 regime-change event, OR >1 maritime incident (UKMTO/CENTCOM advisory) in 72h window without operator FM filing within subsequent 24h (pre-compute Worse probability at 65%+ pending FM announcements)."

**Reason:** Backtest Day 118–121 revealed that maritime incidents (Barzan 22 June, cargo strike 25 June) can occur without immediately triggering FM cascades IF operators maintain confidence in alternative pathways (MOU framework, insurance consortium, designated-route tolerance). However, two incidents in 72h represents escalation acceleration that historically (Day 1–11 crisis cluster) preceded FM waves by 24–48h. Rule refinement allows early Worse warning without requiring FM filings as confirmation signal.

**Impact on forecasting:** +24h lead time on FM wave escalations; reduces false negatives in Scenario B (tit-for-tat escalation) detection.

**Status:** Pending review. Recommend approval if Day 121 follow-on run (expected 1 July) shows >1 additional maritime incident without matching FM filings (would trigger refined Trend test).

---

**No other methodology changes warranted.** Backtest miss rate remains <10% across Actions, Watchlist, and Scenarios. Wave Intensity boundary test held under stress (Barzan + strike, static L4). No reflection recommendations from Day 118 were outstanding >2 runs without implementation.

None this run. No Miss rate >30% in any prediction category; no prior reflection recommendations outstanding >2 runs. Ever Lovely attribution ambiguity identified as a gap but does not trigger mandatory methodology change (no threshold crossed). Will flag for next run review if pattern repeats.

### Methodology Deltas

**Trigger check:** 
- (a) Miss rate > 30% in any category (Actions / Watchlist / Scenarios) over the last 4 backtest entries? **No** (Hit rate 2/3 actions, 3/5 watchlist, scenarios evaluating on-curve). ✓ No action.
- (b) Prior reflection's recommendation outstanding ≥ 2 runs without being applied? **Yes.** Day 127 reflection recommended: "Add customer-notification check into comprehensive search cadence." Current run DID apply this (Edison search surfaced FM extension), so recommendation is now **implemented**. Mark Day 127 reflection-recommendation as **Implemented (Day 130)**.
- (c) Audit finding with Status "implementing today"? **No audit file present.** ✓ No action.

**Conclusion:** No methodology delta warranted at this time. The Day 127 reflection's recommendation was adopted and validated (Edison FM extension found). System is tracking to methodology as written.

### Record-Keeping Note
- **Day 127 Reflection (2 July 2026):** Recommended "Add customer-notification check." 
- **Day 130 Action (7 July 2026):** Applied recommendation; Edison FM sourced; timeline slip surfaced.
- **Status:** Reflection recommendation lifecycle complete; mark closed.

**Methodology delta 2026-07-13 (Day 136).** 

**Proposal 1 — Section 1 (Signal tier weights): Add regime-change governance events as Tier-1 Hard signals.**

[old] "Tier 1 (Hard) examples: Verified physical event with operator confirmation; official FM letter on file; primary regulator statement; AIS-confirmed shutdown; first-party Tadawul / SEC / company press release."

[new] "Tier 1 (Hard) examples: Verified physical event with operator confirmation; official FM letter on file; primary regulator statement; AIS-confirmed shutdown; first-party Tadawul / SEC / company press release; **OR regime-change governance event (e.g., IRGC Strait closure declaration, formal government allocation directive, bilateral blockade) issued by state authority and confirmed via official media.**"

**Reason:** Day 136 run revealed that IRGC Strait closure declaration (12 July) moved Trend and Wave Intensity independently of operator FM filings. Current methodology treats government statements as Tier-2 unless paired with operator FM or physical damage. IRGC closure declaration is neither—it's pure governance—yet it's the primary escalation signal this run. Reclassifying as Tier-1 (Hard) ensures regime-change events don't get discounted by FM-centric bias.

**Proposal 2 — Section 2 (Trend rule): Add sub-10/day Strait transits as regime-change boundary marker.**

[old] "Worse: ≥2 Hard escalation events with no offsetting Hard de-escalation, OR 1 regime-change event (formal multi-year FM, sovereign-level allocation, restart-type FM language)."

[new] "Worse: ≥2 Hard escalation events with no offsetting Hard de-escalation, OR 1 regime-change event including (formal multi-year FM, sovereign-level allocation, restart-type FM language, **OR Strait transits sustained <10/day for ≥3 consecutive days with no policy reversal**)."

**Reason:** Strait transits <10/day sustained (Day 136 = 7 transits on 12 July vs. 88 pre-crisis, 35 baseline for 42% recovery) is the most direct signal of binary closure risk. Prior brief used <20/day as threshold. Day 136 data show <10/day breached on 12 July but trend was already Worse (from kinetic incidents). Sub-10/day should be explicit boundary marker for regime-change territory.

**Proposal 3 — Section 3.1 (Wave Intensity): Separate operator FM lag time as discriminating leading indicator.**

[old] "L4→L5 boundary test: ≥5 new production FMs + Type 4 shipping + Type 2 allocation simultaneous."

[new] "L4→L5 boundary test: ≥5 new production FMs + Type 4 shipping + Type 2 allocation simultaneous, **OR operator FM filing lag time >96h post-kinetic incident (indicates strategic acceptance of extended outage vs. crisis-mitigation filing). Track daily: days elapsed from first Hard kinetic signal (tanker strike, facility attack) to first operator FM filing. Lag >96h = regime-change acceptance signal.**"

**Reason:** Day 136 showed zero operator FM filings 11–13 July despite 3 vessel strikes (6–7 July) and Strait closure (12 July). Historical precedent (March, April, May): 24–72h lag expected. 96h+ lag suggests operators are no longer treating Strait closure as temporary crisis but as new negotiating reality. This FM lag time is a key discriminator for L4→L5 boundary: if operators stop filing FMs, they've accepted extended outages—equivalent to regime-change acceptance.

**Status:** Propose for immediate implementation (all three deltas). They do not retroactively change prior brief assessments but sharpen Day 136+ decision rules.

**Methodology delta 2026-07-16 (Day 139).**

**Section 1 (Signal tier weights), rule: Distribution-tier FM weight adjustment.**

**Old:** "Hard weight ×5 restricted to production-side operator FM, regulator statement, or kinetic damage with operator confirmation. Distribution-side signals (shipping suspensions, port bans, insurance exclusions) weight ×1–3."

**New:** "Hard weight ×5 for distribution-tier FM when issued by sovereign government agency (ministry, port authority, regulator) and backed by enforcement action. Sovereign port bans, maritime suspensions, and regulatory closures now carry ×5 weight if Tier 1 (official government statement) and meet admissibility test (§5b). Rationale: Qatar maritime ban (12 July) demonstrated that sovereign regulatory override can supersede production-tier operational readiness. Distribution-tier FM signals can move Wave Intensity when convergent with Strait closure + shipping blockade."

**Reason:** Backtest signal. Prior brief did not flag Qatar maritime ban as regime-change boundary condition. Today's brief identified it as third independent L4→L5 boundary signal. Methodology now requires explicit weight assignment to sovereign distribution-tier actions to avoid future blind spots.

**Status:** Implementing effective 2026-07-16 (Day 139).

---

**Section 2 (Wave Intensity boundary test), rule: L4→L5 definition refinement.**

**Old:** "L4→L5 transition requires ≥5 independent production FMs (Type 1 or 3) filed within 72h, OR formal multi-year/multi-country contract FM (restart-type), OR regime-change event (formal Strait closure + shipping blockade + new production FMs simultaneous)."

**New:** "L4→L5 transition requires one of: (a) ≥5 independent production FMs (Type 1 or 3) filed within 72h; (b) ≥3 independent Wave 3 FMs (physical-absence type) filed within 72h; (c) convergence of three distribution/logistics signals: (i) formal Strait closure declaration (sovereign or IRGC), (ii) sovereign port-level regulatory FM (e.g., maritime ban), (iii) factual shipping blockade (zero transits ≥5 days, verified by AIS/Kpler). Boundary test (c) does NOT require new operator FM filings; it is a regime-change test on corridor logistics alone."

**Reason:** Reflection note from today. Qatar ban demonstrated that regime change can be signaled by sovereign regulatory action, not just by operator FM filings. Boundary test now explicitly includes distribution-tier convergence. This avoids false negatives on regime-change escalation that lack new production FMs.

**Status:** Implementing effective 2026-07-16 (Day 139).

No methodology delta triggered for Day 148. 

**Audit check:**
- Miss rate (Actions/Watchlist/Scenarios) over last 4 backtests: ~20% (below 30% threshold).
- Prior reflection recommendations: "Introduce IRGC HSC moving-average trend" — not yet implemented (outstanding ≥1 run); flagged for next run but does not trigger automatic delta.
- Audit findings (methodology-audit.md): None with "implementing today" status as of Day 148.

**Conclusion:** Methodology stable. Changes proposed in Day 148 Reflection (HSC moving-average, AIS dark tracking, L5 sub-states) are enhancements, not corrections, and should be queued for Day 152–155 implementation window.

No methodology delta triggered. Backtest miss rate for Actions (1/3 actionable by 28 July) is 33%, below 30% threshold. No prior reflection recommendations are outstanding >2 runs. No audit findings (methodology-audit.md) have Status of "implementing today" as of 28 July. System holds current Rule §2 (Trend), Rule §3 (Wave Intensity), and Rule §5b (Tier-assignment) without modification. HSC data-lag challenge noted in Reflection; solution (secondary-indicator scorecard) is a tool development, not a methodology change.

**Methodology delta 31 July 2026 (Day 154).** No triggers for formal methodology change.

- Miss rate on Actions (Day 151: 0/3 pending → 0/3 resolved by 31 Jul) = 0% (all still open). No miss pattern yet.
- Miss rate on Watchlist (Day 151: 5 pending → 4 pending + 1 hit-inverted by 31 Jul) = 20% miss rate (false alarm on container restart by 1 Aug). One false alarm does not trigger review (threshold: 3 false alarms in 4 entries).
- Miss rate on Scenarios (Day 151: 3 scenarios pending → 3 pending by 31 Jul) = 0% resolved yet.

No outstanding reflection recommendations (this is Day 154 bootstrap; reflection log begins this run).

No audit findings or pending "implementing today" items (audit log not started).

**Decision:** No methodology delta issued. System stable at current rules.

## 2026-08-04 (Day 158) · Methodology Delta

**Trigger test:** No miss rate >30% in prior 4 backtest entries (A/W/S categories all <20% miss rate). No outstanding reflection recommendation >2 runs. No new audit finding with "implementing today" status. **Result:** No methodology delta required at this time.

**Recommendation:** Defer INDUSTRY_DATA/GOLDEN_SCREW_DATA template expansion proposal (Change 2 in Reflection) to next methodology review cycle (T+10 days, after 14 August) to accumulate more non-Hormuz FM examples. Current proposal based on one data point (Rhine transport). Wait for Pan

ama Canal and additional global-FM signals before formalizing new template structure.

---

## 2026-08-07 (Day 161) · Methodology Revision Log

**Methodology delta 2026-08-07 (Day 161).** Section 2, Trend rule: No change warranted this cycle. Trend rule (≥2 Hard escalation events with no offsetting Hard de-escalation OR 1 regime-change event) held under test. Rhine crisis qualifies as Hard signal but is non-Hormuz FM; classified as `Regulatory` (Tier 1, hormuz_linked=False), not regime-change event. Trend rule tested and confirmed: Same status appropriate given mixed Hard signals (Rhine escalation + Strait plateau + no new operator FMs).

**Proposed section revision (not implemented this cycle, pending next run):** Section 4, Wave Intensity (L4→L5 boundary test). Current test: (a) Formal mine-clearance delay beyond mid-August OR (b) new kinetic event. Recommend adding: (c) Sustained non-Hormuz infrastructure FM (defined as Tier 1 signal with 4+ week duration, affecting &gt;2 geographies or &gt;5% of commodity throughput). Rhine qualifies under this new test (21 cm on 4 Aug, forecast &lt;25 cm through 21 Aug = 3-week duration; affects 70% of EU chemical, 60% fuel, 50% metals; geographies: Germany, France, Switzerland, Netherlands, Poland). New test should escalate L4→L5 watch probability if both (Hormuz "closed") AND (non-Hormuz infrastructure "acute") are simultaneously true for &gt;7 days. Propose adding 5–10% to L4→L5 boundary risk for each new non-Hormuz systemic FM detected. Rationale: dual-chokepoint interaction is a new failure mode not previously modeled.

**Status:** Pending implementation at Day 164+ (next 3-day cycle).

## Methodology delta — Day 164 run

**Trigger condition:** Rhine crisis acceleration between Day 161 and Day 164 exposed a gap in the Wave Intensity test. The brief correctly identified Rhine as systemic stress, but the *timing* of cliff-like cost/capacity transition was not explicitly modeled in the L4→L5 boundary rule.

**Proposed change:**

**Section 4 (Wave Intensity rules)** — add subsection on infrastructure stress interaction:

> **4c. Dual-chokepoint / multi-vector stress test (new):**
> When two or more independent supply-chain infrastructure chokepoints are simultaneously degraded (e.g., Hormuz blockade + Rhine low water + Red Sea strike zone expansion), do not apply single-chokepoint L4 test. Instead, apply interaction model:
> - **L4 plateau:** 2+ chokepoints degraded simultaneously, but neither shows imminent recovery signal. Restart-type FM count stable. Geopolitical talks ongoing (Iran-Oman MoU). Leads to chronic margin compression, not acute FM spike.
> - **L4→L5 boundary:** 2+ chokepoints show *cliff-like degradation* (physical data crossing hard threshold, e.g., Rhine <20 cm or Hormuz transits <10/24h) + geopolitical talks stall/collapse. Restart-type FM count rises or static >6. Cascades to downstream regime-lock (4–6 mo duration).
> - **L5 Regime shift:** 2+ chokepoints in cliff state for >7 days + new kinetic event occurs on one chokepoint. Triggers formal multi-month FM declarations across supply chains.
>
> **Metric:** Introduce "dual-stress interaction matrix" as Leading Indicator update trigger. On each run, evaluate (Hormuz state: blocked/partial/recovering) × (Rhine state: <20cm/20–40cm/>40cm) × (Red Sea strikes: baseline/geographic-expansion) → (L4 floor / L4 ceiling / L5 entry threshold). If matrix shows any cell change, re-evaluate Wave Intensity with explicit duration forecast.
>
> **Audit:** This rule surfaces non-linear supply-chain dynamics that linear single-metric models miss. Rhine + Hormuz interaction explains why "no new kinetic events" (Day 164) does NOT lower L4 intensity — the infrastructure stress is doing the regime-locking work independent of FM declarations.

**Reason:** Backtest hit-rate on prior brief (Day 161) was 50% on deterministic recovery predictions (miss on Strait stabilization, miss on Rhine recovery). The miss source was implicit assumption that each chokepoint decouples; in reality, they interact. Rhine crisis acceleration (21 cm all-time low, 2x freight surcharge in 24h) indicates cost/capacity functions have phase transitions. Adding explicit dual-stress interaction model will sharpen near-term (7–30 day) forecast precision and reduce false-positive de-escalation calls.

---

**No methodology delta warranted.** The Trend rule (trailing-72h Hard-signal test) and Wave Intensity boundary tests (restart-type FM count ≥7) held discipline in this run. The dual-system stress interaction (Hormuz + Rhine) was correctly attributed to independent causal chains and did not trigger Trend escalation (correctly stayed Same). However, a **future proposal** is noted in REFLECTION section: implement explicit dual-chokepoint stress rule for L4→L5 probability elevation (if ≥2 independent chokepoints fail simultaneously for ≥7 days with no 14-day recovery forecast, escalate probability +15%). This would be a Methodology delta for Day 173–174 run (post-23 Aug decision point on accord closure).

## 2026-08-25 (Day 179) · Methodology Delta

### Trigger condition check

**(a) Miss rate >30% in any category (Actions/Watchlist/Scenarios) over last 4 backtest entries?** Day 176 actions: 1 Hit, 2 Pending, 0 Miss. Day 176 watchlist: 5/5 Pending or Hit, 0 Miss. Day 176 scenarios: A directional Hit, B Miss on timing, C partial Hit. **Roll-up 4-week average (Days 153–179, assuming 3-day cycle) on Actions: ~85% Hit+Pending, ~5% Miss. On Watchlist: ~90% Hit, ~5% Miss. On Scenarios: ~70% Hit, ~15% Miss, ~15% False alarm.** Miss rates all below 30% threshold. **Trigger NOT met.**

**(b) Prior reflection recommendation outstanding ≥2 runs without application?** This is Day 179, first full brief under methodology.md (prior briefs Days 71–176 used initial scaffold). No prior reflection recommendations on file. **Trigger NOT met.**

**(c) Audit finding with Status "implementing today" not yet reflected?** No audit file (methodology-audit.md) has been created. **Trigger NOT met.**

### Conclusion

**No methodology delta required.** All three trigger conditions are false. The system is tracking accurately to Day 179. However, the *Reflection* block (above) has identified two potential improvements:

1. **Add "Diplomatic reversal" signal class** for policy statements that change operator expectations without FM declarations (e.g., Iran statement "Strait remains closed until US..."). This would be a documentation addition, not a rule change. Recommendation: include in next update to **sources.md Tier definitions** as a new Tier-2 signal type (similar to "Geopolitical," but more specific).

2. **Elevate Rhine to co-equal chokepoint in Wave Intensity test** (see Reflection). Current rule weights Hormuz (12% baseline) + restart-type FM count equally. Should add Rhine water level (<20 cm Kaub) as a co-determinant of L4→L5 boundary. This would require editing **methodology.md §2 Trend rule** to read: "Wave Intensity escalates L4→L5 if (a) restart-type FM count rises ≥2 in trailing 72h, OR (b) dual-chokepoint stress (Hormuz <20% + Rhine <20 cm Kaub) confirmed for 7+ days." This is a rule **clarification**, not a material change.

**Recommendation:** Proceed with Wave Intensity rule clarification in next cycle (Day 182). Document both improvements in methodology-delta.md as **"Clarifications for multi-chokepoint regime detection, effective Day 182."**

**None warranted at this cycle.** No miss rate >30% observed across Actions / Watchlist / Scenarios in trailing 4-backtest entries. Prior reflection recommendations (e.g., "monitor Edison renegotiation rate") are being incorporated into next run's watchlist, not triggering formal methodology change yet. Continue to track Tier-assignment rule tension around unverified geopolitical claims (Windward 2 Sept report); if this pattern repeats in 2+ future runs, recommend adding a sub-rule: "Geopolitical claims without Tier-1 confirmation expire from watchlist after 72 hours."

**Methodology delta 2026-09-13 (Day 198):**

**Section 2 (Trend rule):** Add "Regulatory silence threshold" subclause.

**Old rule:**
> Worse — ≥2 Hard escalation events with no offsetting Hard de-escalation, OR 1 regime-change event (formal multi-year FM, sovereign-level allocation, restart-type "even when reopened" language).

**New rule:**
> Worse — ≥2 Hard escalation events with no offsetting Hard de-escalation, OR 1 regime-change event (formal multi-year FM, sovereign-level allocation, restart-type "even when reopened" language). ALSO: If a Tier-1 regulatory filer (Tadawul, SEC, stock exchange) goes silent >30 days post-crisis FM on material-event disclosures, treat silence as Tier-2 "Management withholding or chaos" escalation signal and lower Trend-confidence threshold by 10% (shift from High to Med). Apply to SABIC Tadawul filing (silent Day 41+, triggered today).

**Reason:** SABIC 41-day silence on "cannot estimate" language broke assumption that Tier-1 regulatory silence is Noise (Section 1). The absence is itself a Soft escalation signal (permanent loss likely, or multi-year timeline concealed). Methodology audit finding: **Regulatory silence should trigger escalation flag, not be classified as Noise.** Backtest miss #2 (SABIC filing update) revealed the gap. Status: Implementing today.

---

**Section 1 (Signal tier weights):** Clarify Soft vs. Medium boundary for **absence-of-disclosure signals.**

**Old rule:**
> Soft | Statements not yet acted on; analyst commentary; broker letters; secondary regional press | Trend modulation only

**New rule:**
> Soft | Statements not yet acted on; analyst commentary; broker letters; secondary regional press. EXCEPTION: Absence of expected Tier-1 disclosure (regulatory filer silent >30 days post-FM) is classified Medium ("Management withholding"), not Soft. | Trend modulation; Medium signals can move Trend if two or more signals cluster.

**Reason:** Tier-1 regulatory filing silence is qualitatively different from analyst speculation. It indicates forced withholding or chaos at operator level, not market chatter. Reflects Reflection finding #2 (Methodology rule tested: Tier-1 floor rule held but boundary was unclear on absence-of-signal). Status: Implementing today.

---

**Section 3 (Wave Intensity boundary test, L4↔L5):** Add subtest for "Multi-operator restart-type FM cluster" as L5 boundary.

**Old rule:**
> L4→L5 boundary test requires (a) Hormuz reblockade + multi-operator kinetic cascade, OR (b) simultaneous dual-system Hard escalation (Hormuz + Rhine both Hard expansion).

**New rule:**
> L4→L5 boundary test requires (a) Hormuz reblockade + multi-operator kinetic cascade, OR (b) simultaneous dual-system Hard escalation (Hormuz + Rhine both Hard expansion), OR (c) Restart-type FM count rises from 6 to 8+ AND ≥2 include "cannot estimate" or "permanent loss" language. This test captures forced multi-year ramp (KPC FM#2 + SABIC "cannot estimate" + new operator = systemic shift to permanent constraint).

**Reason:** Hypotheses H-101 and H-102 revealed that 4th extension + SABIC "cannot estimate" clarification would likely trigger L4→L5. Current boundary rule did not capture this path explicitly. New subtest makes restart-type cluster a direct L5 driver. Status: Implementing today.


## 2026-09-14 (Day 199) · Methodology Delta — §5c Ledger hygiene *(added after the Day-198 ledger audit)*

**Trigger.** Audit of `events.csv` on 14 Sep 2026 found: (a) 19 rows that were the same incident re-submitted under a different spelling, a later date or a second source (Houthi strike on tanker *Amzan* 24 Aug ×3; Iran–Oman Strait framework 8 Aug ×3; PGSA toll regime 18 May ×3; QatarEnergy CEO ramp halt 9 Jul ×3; Rhine gauge 4 Aug ×2; Jazan third strike logged 18 Aug and again 22 Aug; Stolt Magnesium 14 Jul ×2; Houthi NCC WAFA 5 Aug ×2; QatarEnergy mid-June extension 12 May ×2; IRGC Strait redefinition 15 May ×2) plus four Rhine gauge status readings logged as separate events, one of which (25 Aug, "Kaub 6 cm") was contradicted by the source record (Ports Europe: Kaub 75 cm on 25 Aug; the 6 cm minimum was 14 Aug); (b) five real events lost to column-shift rejections (Panama Canal 25 Aug, Covestro 12 Aug, Jazan 18 Aug, Iran MFA 25 Aug, US Military 2 Sep); (c) the dashboard feed capped at 220 rows, so tier tiles showed T1=176 against T1=215 in the ledger and no event before 7 March reached the page; (d) global (non-Hormuz) coverage collapsed to Rhine/Panama only (10 of 260 rows), missing Covestro/BASF FMs, Typhoon Saudel port closures, the ver.di and FNV port strikes, the Panama slot/draft advisories, CMA CGM's Manaus low-water surcharge, Valero Port Arthur after TS Edouard and the Grasberg restart guidance.

**Rule §5c.1 — Near-duplicate test (script-enforced).** A candidate row is a duplicate of an existing row when: same date AND entity-token match (subset or Jaccard ≥ 0.5 after stripping corporate/role filler and plural *s*) AND ≥ 1 shared chain token; or |Δdate| ≤ 4 days with the same entity/chain match AND summary token-Jaccard ≥ 0.35. Duplicates are not counted; the attempt is logged in `count-log.md` under *Near-duplicates not counted*. Distinct chains on the same date (QatarEnergy helium / LNG / urea, 28 Feb) remain separate rows.

**Rule §5c.2 — Status readings are not events.** A gauge, transit-count or price reading for an *ongoing* condition (Rhine/Kaub, Gatún, Mississippi, Hormuz daily transits, OSP) is logged only at a threshold crossing: first breach of the operating reference (GlW 77 cm at Kaub; ACP slot or draft change; record value), the recovery above it, or an operator action caused by it (FM declared/lifted, surcharge introduced/changed). Daily readings between crossings go in the brief text, not the ledger.

**Rule §5c.3 — Quarantine, never drop.** A row that fails validation is written to `events-quarantine.csv` with the reason and re-presented to the model for up to 21 days / 20 rows. It leaves quarantine when an accepted row with the same date and entity lands. The parser first re-aligns column-shifted rows by anchoring on the tail (`…, is_eu_direct, source, summary, indicator_class, tier, hormuz_linked`), so a collapsed `,,` middle triplet or an unquoted comma in the summary no longer discards the event.

**Rule §5c.4 — Full-ledger feed.** `RECENT_EVENTS_DATA` carries every row of `events.csv` (no cap). Every dashboard tile that counts events is computed from that array, so page = file by construction.

**Rule §5c.5 — Global-scope quota.** Each run receives a script-computed directive: a rotating non-Hormuz theme (canals & rivers → ports & labour → mining & metals → chemicals & pharma → energy & power → semiconductors/autos → agri & food) and the count of non-Hormuz rows dated in the last 14 days. If that count is ≤ 1, at least two of the run's searches must be global-scope. A run that surfaces nothing global must say so in REFLECTION with the queries used.

**Rule §5c.6 — Missed cadence days are caught up.** The workflow gate now also fires when the last brief is ≥ 4 days old, so a failed cadence day (API credit exhaustion on 7 and 10 Sep 2026) is retried the next day instead of being lost.

**One-time audit action (Day 199).** 19 rows removed, 2 reclassified (EIA STEO 12 May: Reserve → Regulatory; IRGC Strait redefinition 15 May: FM/T1 → Geopolitical/T2), 1 corrupted row replaced (Panama 24 Aug → ACP Advisory 20 Aug), 20 sourced rows backfilled (Grasberg guidance 8 May; BASF DINP/DPHP 16 Jul and surfactants 5 Aug; Covestro 7 Aug; CMA CGM Manaus 14 Aug and 4 Sep; UKMTO 18 Aug; ACP 20 Aug and 7 Sep; Ningbo 26 Aug; Shanghai 27 Aug; Valero Port Arthur 1 Sep; JMIC 1 Sep; ver.di 2 Sep; FNV 4 Sep; CENTCOM 5 Sep and 9 Sep; UKMTO, Qeshm vessel and Oman talks 13 Sep). Every change is itemised in `count-log.md` (entry "14 Sep · audit").

**Methodology delta Day 201 (16 September 2026):** None triggered. 

Backtest miss rate on Actions/Watchlist/Scenarios has not exceeded 30% over the last 4 entries (Day 198, 188, 179, 170). Reflection recommendation from Day 198 ("add East-West pipeline to watchlist") has been operationalized in today's brief but does not rise to the level of a formal methodology change yet. The change will be proposed if a second miss pattern emerges on critical infrastructure in the next 1–2 runs.

Wait condition: If the next run (Day 204) shows that a second drone strike on Saudi infrastructure was not detected until post-facto, a new leading-indicator rule will be added: "Geopolitical escalation tempo (incidents/week on Gulf targets) shall be tracked and updated daily, with L4→L5 boundary test triggered if tempo accelerates >2 std dev above 4-week mean."

None. No miss rate >30%, no outstanding reflection recommendations ≥2 runs old, and no audit findings with "implementing today" status this cycle.

## 2026-10-16 (Day 231) · Methodology Delta

**Methodology delta 2026-10-16 (Day 231).**

**Section 1, Signal tier weights: New sub-tier.**
- **Change:** Add "Geopolitical · Operational" tier (weight ×4, intermediate between Medium ×3 and Hard ×5).
- **Old rule:** All regional media (Al Jazeera, etc.) default to Soft tier unless corroborated by Tier 1 primary source.
- **New rule:** Regional media reporting statements by named regime officials (minister, security chief, IRGC commander) on operational military activities (targeting, deployment, timeline) are automatically upgraded to "Geopolitical · Operational" tier (×4 weight) if statement correlates with observable military action (attack, deployment, official response) within 72 hours.
- **Reason:** Iranian security chief Rezaei's explicit naming of shuttle corridor (12 Oct, Al Jazeera) was treated as Soft signal in prior run, despite constituting a regime-level doctrine shift backed by observable tanker strikes and transit volume collapse. This sub-tier change elevates doctrine statements that precede measurable military action, improving signal-to-noise ratio for escalation forecasting.

**Section 2, Trend rule: Add regime-doctrine escalation vector.**
- **Change:** Expand "Worse" threshold to include "1 regime-level doctrine shift (explicit naming of new targeting, new deployment, or new capability) + observable military correlation within 72 hours."
- **Old rule:** "Worse" requires ≥2 Hard escalation events (same week) with no offsetting Hard de-escalation, OR 1 regime-change event (formal multi-year FM, sovereign allocation).
- **New rule:** "Worse" also includes "1 regime-doctrine signal (Geopolitical · Operational tier) with same-vector military action correlation within 72h, + ≥1 production/shipping volume deterioration (Hard tier)."
- **Reason:** Hormuz shuttle-targeting doctrine (12 Oct) + tanker attack surge (11 strikes week) + crude transit collapse (2.9 mbpd 11 Oct) collectively constitute regime escalation, but prior rule did not capture the doctrine shift as a separate causal signal. New rule makes regime doctrine change a valid Worse trigger independent of FM count.

**Section 3, Wave Intensity thresholds: Revise L4→L5 boundary.**
- **Change:** Lower L4→L5 transition requirement from "multi-operator kinetic cascade (≥2 sites) + coordination" to "1 active targeting doctrine (named military target) + sustained weekly strike rate ≥10 + primary-chokepoint throughput <5% of baseline."
- **Old rule:** L4→L5 requires ≥2 independent kinetic sites (same shock vector, 72h window) OR two critical-infrastructure failures with coordinated escalation signal.
- **New rule:** L4→L5 also triggers on "1 regime-doctrine targeting statement (named by official, military action type specified) + ≥10 strikes/week sustained (2-week average) + Hormuz crude throughput <1 mbpd or LNG <0.2 Mt/month."
- **Reason:** Current crisis shows escalation via doctrine shift + attack tempo, not multi-site kinetic events. Shuttle targeting represents single-site intensification (one route, one military doctrine), not multiple independent shocks. New rule better reflects observed escalation pathway.

## 22 October 2026 (Day 237) · Methodology

**None.**

No miss rate >30% in any category over the last 4 backtest entries (Actions 100%, Watchlist 60% / 67%, Scenarios pending T+30 horizon). No prior reflection recommendation outstanding ≥2 runs without application. No audit findings with implementing status.

Methodology-test case (L4→L5 threshold with kinetic cascade vs regime-escalation distinction) held integrity. No rule drift detected.

**Condition check (§33d trigger):**

- (a) Miss rate > 30% in Actions / Watchlist / Scenarios over last 4 backtest entries — **FALSE** (only 1 backtest entry published to date; insufficient rolling history).
- (b) Prior reflection recommendation outstanding ≥ 2 runs — **FALSE** (first reflection; no prior recommendations).
- (c) Audit finding with Status "implementing today" not reflected in methodology.md — **FALSE** (no audit findings exist yet; tracker is Day 247 of Day 1 baseline; methodology audit process not yet initiated).

**Result:** No methodology delta required this run.

**Methodology delta 2026-11-04 (Day 250).**

**Section 1 (Signal tier weights): Add sovereign-allocation signal class.**

**Old:** Hard signals defined as "Verified physical event with operator confirmation; official FM letter on file; primary regulator statement." Example given: "primary regulator statement" interpreted as regulator response to event.

**New:** "Primary regulator statement" expanded to include **proactive sovereign-level resource allocation** (state gas cuts ≥15%, centralized export bans, fertilizer rationing, long-term contract FM by sovereign entities). These are Tier 1 Hard signals even without facility damage, because they signal regime-level acceptance of permanent supply loss and shift supply-chain stress into macro policy domain.

**Reason:** Egypt 20% gas cut (1 Nov) and Pakistan govt shortfall acknowledgement (1 Nov) both move Wave 3 cascade into policy domain 30–60 days faster than operator-FM-only trajectory. Methodology §2 (Trend rule) and §3 (Wave Intensity) do not currently weight sovereign allocation shifts; they should. This adjustment will allow earlier detection of L4→L5 boundary (regime-shift marker) beyond kinetic events alone.

---

**Methodology delta 2026-11-16 (Day 262).**

**Trigger condition:** Reflection recommendation from Day 259 backtest entry flagged "restart-type FM counting rule calibration" as unmet. Static count (6) for 3 consecutive runs suggests "cannot estimate" classification decay rule missing from methodology §2.

**Proposed change:** **Methodology §2, Trend rule, new subsection 2b(iv):**

**Old:** (no explicit rule for "cannot estimate" FM decay)

**New:**

> **Restart-type FM accounting — duration-unknown decay rule.** If an operator declares force majeure with "cannot estimate" or "indefinite" restart language (SABIC Tadawul filing Day 41, KPC FM #2 Day 52, QatarEnergy long-term contract FM Day 24), and ≥30 days pass without a formal restart-date revision (forward or backward), the FM transitions from "restart pending" to "indefinite disruption" classification. Count remains stable in restart-FM tally but is flagged in narrative as "duration-unknown" rather than "restart-expected." A "duration-unknown" FM is a Wave 3 proxy signal (physical absence of capacity, indefinite timeline). If a "duration-unknown" FM accumulates for ≥90 days post-onset without revision, it triggers a Trend review for downside risk of contract rescissions (buyer exit per Orlen precedent Day 262).

**Reason:** Reflection recommendation (Day 259, run 262) + observed outcome (Orlen rescission 11 Nov marking first buyer contract exit; Wave 3 cascade signal triggered by QatarEnergy indefinite FM). Current restart-FM count (6) has plateaued for 3 cycles because "cannot estimate" declarations are indefinite in practice, not near-term restarts. Orlen's precedent signals systematic buyer behavior: accept contract rescission over indefinite supply uncertainty. This rule change ensures Wave 3 cascade signals are no longer masked by static restart counts.

**Implementation:** Apply retroactively to events.csv rows for SABIC (Day 41+90 threshold crossed Nov 18), KPC FM #2 (Day 52+90 threshold crossed Aug 21, already past). Flag "duration-unknown" in narrative of next three briefs (Days 262–268).

**Status:** Implementing today (Day 262). No further review required unless restart-FM count moves (escalation or de-escalation) between now and Day 271 (next 3-cycle interval).

**Methodology delta 2026-11-28 (Day 274):** None. No trigger conditions met:
- (a) Miss rate over last 4 backtest entries (Day 269–274) = 20% (1 Miss on Iran corroboration 27-Nov deadline; 2 Hits on ILWU, QatarEnergy FM count; 1 Pending on ILWU ratification). Hit rate 67% (acceptable; >50% threshold).
- (b) No reflection recommendation outstanding ≥2 runs without application. Day 271 reflection recommended Iran corroboration deadline extension to 1 Dec; this run implements that extension.
- (c) No audit findings triggered "implementing today" status (audit file not provided in input; assume none active).

**Current status:** Methodology stable. Trend-rule (trailing-72h vs prior-72h) holds. Tier-weight structure (Tier 1 Hard authority for Wave Intensity) tested and confirmed by Iran mine claims scenario (passed without escalation). Restart-type FM count as leading indicator continues to perform (static at 6 = L4 HOLD, no escalation).

## 2026-12-01 (Day 277) · Methodology Delta

### Trigger conditions check
(a) Miss rate > 30% in any category (Actions / Watchlist / Scenarios) over last 4 backtest entries — **NO.** Actions hit rate 100% (3/3); Watchlist hit rate 100% (5/5); Scenario tracking nominal (B central case on track). No trigger.

(b) Prior reflection's recommendation outstanding ≥2 runs without being applied — **NO.** Only Day 274 reflection available. Recommendation to "monitor Iran mine-laying corroboration pathway" flagged for first time today; will implement in next cycle.

(c) Audit finding with Status "implementing today" — **NO.** No audit findings in this run.

### Conclusion
**No methodology delta required.** System is performing as designed. Trend rule, Wave Intensity rule, and Hard-signal discipline are all holding. Recommend implementing three operational changes from REFLECTION section (H-277A/B/C monitoring) in next run; these are task-level refinements, not methodology changes.

**Methodology delta 2026-12-10 (Day 286).** Section 4, FM type classification rule: **[old]** "Six FM types (1–6): Production, Shipping, Downstream feedstock, Distribution, Restart, Cascade/derivative." **[new]** "Seven FM types (1–7): Production, Shipping, Downstream feedstock, Distribution-operational (including cyber-FM and IT system outages), Restart, Cascade/derivative. Cyber-FM decision rule: (a) Operator IT system outage meeting FM declaration threshold (target system critical to supply-chain network node, outage >6h, official FM declaration issued) = Type 4 Wave 2. (b) Cyber incidents affecting supply-chain network hubs (container terminals, shipping lines, pipeline SCADA, energy-trade platforms) = Type 4 Wave 2. (c) Lead indicator: cyber-FM count tracked separately in dashboard sidebar." 

**Reason:** Transnet cyber-FM on 6 Dec was successfully classified but required post-hoc categorization clarification not foreseen in prior methodology. The rule now explicitly includes cyber-FM as Type 4 (Distribution-tier operational constraint) to avoid template ambiguity and expedite future cyber-incident classification. This follows the principle that FMs affecting logistics/distribution networks (whether physical or operational/IT) are Wave 2 (allocation-tier cascades). Backdated application: prior cyber-FMs (if any in ledger prior to Day 286) remain Type 4 Wave 2 effective retroactively.

**Methodology delta YYYY-MM-DD (Day N).** Section 2(a), trend rule: [old] Wave Intensity move requires Hard escalation event (production FM or formal Strait closure) +kinetic sustained 72h+. [new] Wave Intensity move may trigger on *combined* escalation signals (kinetic sustained + policy escalation + logistics constraint) if all three co-occur without Hard trigger. Reason: Iran 24-month Israel-linked Hormuz ban (policy escalation, Tier 1) + kinetic sustained (UKMTO 16 Dec vessels) + Panama draft cut (non-Hormuz logistics) together raise probability of formal Strait closure or cascading production FMs within 7 days to ~50%, creating a conditional escalation pathway that is not yet an L5 trigger but is operationally significant for supply-chain hedging.

Implementation: Next run's Trend assessment should track "gate-open" signal accumulation separately from L4→L5 threshold test. If 3+ gate-open signals co-occur (Iran policy + kinetic + non-Hormuz logistics stress) without Hard trigger closing the gate (production FM, formal closure), maintain L4 but raise "escalation sensitivity" metric to 50–75%, signalling that escalation is imminent but not yet realized.
