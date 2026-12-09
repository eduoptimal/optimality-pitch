# optimality.ai — Pitch Deck (15 slides)

**Fail-closed AI you can prove. Every decision certified or refused — never guessed.**

Founder: Eduardo Perez Denadai · eduardo@optimality.ai · www.optimality.ai
© 2026 optimality.ai · All rights reserved.

---

## Slide 1 — Title

> **Fail-closed AI you can prove.**
>
> The decision layer for AI agents: every action is certified or refused — never guessed.

Live products: Mjölnir Fleet · Mjölnir Decide · Mjölnir ML
Standard: AISP (AI Safety Protocol I & II) · Research and books underneath

Tags: AI agent governance · signed receipts · physical AI safety · certification

---

## Slide 2 — Problem

**Agents act. Scores cannot prove anything.**

- **Silent allow.** A probability passes; the policy was never actually satisfied.
- **Confident wrong.** A bounded check certifies an action inside contradictory facts — *Phantom Standing*.
- **No audit artifact.** When a regulator, insurer or court asks *why*, nothing replays.

“Probably fine” is not a liability answer. Regulated buyers need a **binary, replayable decision**.

---

## Slide 3 — Solution

**Certified or refused.**

```
claimed action + declared facts + pinned policy hash
                    │
                    ▼
      Ω-certifiable gate  ── strict function of verified facts & declared rules
                    │
   release · ask · abstain · deny   + reason + one next action
                    │
                    ▼
 signed receipt (policy hash · facts · verdict · Ed25519) ──► offline replay
```

- **Refusal is computed, not chosen.** Missing, stale, invalid or contradictory evidence mechanically abstains.
- **No model casts the deciding vote.** It may fill a missing fact, nothing more.
- **Every verdict is signed and replayable** by a third party, deterministically.

> A probability is a forecast. A certificate is a fact about the decision.

---

## Slide 4 — Products

**Three products, one fail-closed stack.**

| Product | What it is | Status |
| --- | --- | --- |
| **Mjölnir Fleet** | Safety harness/control plane for autonomous coding agents: gates at execution, routes to humans, signs certificates, replays offline. | Live control plane (login) |
| **Mjölnir Decide** | Governance bus: pinned policy + claimed action → typed standing, reason, one next action, Ed25519 receipt. Policy DSL. | Live, free API keys, 5 industry flows |
| **Mjölnir ML** | Open-source package: wrap any predictor with a declared policy and replayable certificate; abstain by construction. | On PyPI (`mjolnir-ml`) |

Shared guarantees: fail-closed · typed reasons · signed receipts · offline replay.
**Scope stated honestly:** we certify policy conformance — not semantic safety, evidence truth, or legal compliance.

---

## Slide 5 — Proof

**What a buyer, auditor or insurer can verify.**

| Receipt field | Why it matters |
| --- | --- |
| Policy hash | The exact rules are pinned; no silent policy drift |
| Facts + freshness | Fresh vs stale vs absent changes the verdict; unsigned facts earn `declared`, never `certified` |
| Verdict + reason | `release` / `ask` / `abstain` / `deny` with one stable code and one next action |
| Ed25519 signature | Non-repudiable; recomputable offline |
| Replay | Deterministic check — no solver, no model, no trust in us required |

**Refusals are evidence too:** “path outside declared workspace” is a certified fact guarantee, exactly what an
incident review needs.

---

## Slide 6 — AISP: the standard and the certification business

**Open standard. Binary certification. Public receipts.**

Three layers: **12 papers** (open science) · **5 trust principles, 15 controls**, audit workbook, maturity model
(open standard) · **reference tools**, including the hardest Tier-3 guarantees.

Certification:

- **Enterprise:** AISP-1 (transactional & financial AI) · AISP-2 (operational & enterprise AI) · Type I / Type II
  exams · autonomy tiers 1–3.
- **Professional:** Associate · Practitioner · Auditor.
- **Binary pass rule, public receipt, independent verification.**

Adoption is open (GitHub); **we are the reference implementation** — and certification is recurring, high-margin
revenue with an auditor channel.

---

## Slide 7 — Market

**Agents are in production. Audit is arriving.**

- Agents hold real credentials: money, records, code, patient data, infrastructure.
- EU AI Act logging/oversight, internal controls, insurer and third-party audit — “explainable” is becoming
  “checkable”.
- Certification is a buying motion enterprises already run: SOC 2, ISO 27001 — now AI assurance.

| Layer | Reality |
| --- | --- |
| AI governance / GRC software | fast-growing, regulation-driven |
| Certification & assurance | recurring, margin-rich |
| **SAM** | ~5,000 regulated AI-deploying enterprises |
| **3-yr SOM** | accredited enterprises + Fleet seats + credentials |

Two buyers, one artifact: **security/platform** buys Fleet and Decide; **risk/compliance** buys AISP.

---

## Slide 8 — Physical AI safety

**Digital agents can be rolled back. Physical agents cannot.**

- **Same gate, control-loop grade.** Proposed action + sensor-attested facts (workspace, separation, force,
  freshness) + pinned safety policy → `release` / `ask` / `deny` with a signed receipt. Missing or stale evidence
  refuses; outside the watchdog budget it **fails closed**.
- **Phantom Standing is the failure we detect:** a bounded world model certifying “safe to move” inside an
  inconsistent state.
- **Receipts for incident and regulatory review:** facts, policy hash, verdict, reason, signature — replayable.

Applies to industrial and surgical manipulators, AMRs, drones, autonomous vehicles, safety PLCs, ROS 2 buses.
Scope: conformance to the declared safety policy — the evidence layer a UL 4600 / ISO 10218 / ISO 26262 case cites.

---

## Slide 9 — International-standards alignment

**Built to international-standards rigor — and it produces the evidence.**

| Standard / regime | What we produce |
| --- | --- |
| **ISO/IEC 42001** — AI management systems | 15-control workbook + per-decision receipts |
| **ISO/IEC 23894** — AI risk management | typed reasons, freshness rules, recorded guarantees |
| **EU AI Act** Art. 12 / 14 | signed, replayable logs; `ask`-band human routing |
| **NIST AI RMF** | measured, reproducible conformance evidence |
| **SOC 2 / ISO/IEC 27001** | fail-closed gates + non-repudiable receipts for privileged actions |
| **UL 4600 · ISO 10218 · ISO 13482** | policy-conformance certificates per physical action |
| **ISO 26262 / IEC 61508**-style assurance | deterministic decision chain as the trust anchor |

AISP is complementary to these standards, not a replacement; accreditation of our program is a funded milestone
(standards mapping audit + SOC 2).

---

## Slide 10 — Traction

**Shipped, not promised.**

| Asset | Evidence |
| --- | --- |
| **Mjölnir Fleet** | Live control plane with login; gates execution, signs, replays |
| **Mjölnir Decide 1.0** | Live model, free API keys, policy DSL, 5 industry flows |
| **Mjölnir ML** | Open-source on PyPI |
| **AISP** | Open standard on GitHub; 5 principles / 15 controls; enterprise + professional tracks; public verification portal |
| **Books** | 4 published *Safe AI Engineering* titles (ISBNs, Amazon) |
| **Research** | 12 AI-safety + 2 compliance + 2 practitioner articles; 13+ open reports |
| **Verified core** | Zero-`sorry` Lean 4 corpus; 330 audited theorem rows (33 full, 42 partial, 255 openly logged) |

**Claims we stand behind:** 0 false certificates by construction · 100% of claims carry machine-checkable evidence.

---

## Slide 11 — Business model & GTM

**Four revenue lines. Three motions. One trust stack.**

| Revenue | Motion |
| --- | --- |
| **Certification (AISP)** — accreditation + professional credentials | Developer funnel: free Decide API, PyPI, open AISP workbook |
| **SaaS (Fleet)** — per-org / per-gate control plane | Enterprise: pilot on one high-risk action path; receipts in week one |
| **API (Decide)** — free tier → metered production | Accreditation: converts pilots into annual assurance contracts |
| **OSS & media** — ML package, books, research | Auditor/insurer channel: certified auditors request our receipts |

Unit economics: **>80% gross margin** on software/certification · **CAC <$15k** per enterprise deal · **payback
<6 months** at $45k ACV.

---

## Slide 12 — Competition & moat

**We are the certificate layer.**

| Category | Gap |
| --- | --- |
| Probability guardrails (e.g. Jev-style decision models) | score an action; cannot certify a rule or produce a replayable receipt |
| Policy engines (OPA, Cedar) | boolean allow/deny; no evidence, no typed refusals, no offline audit |
| AI governance / GRC suites | document controls; do not decide actions or sign receipts |
| Formal verification services | sound but manual; not per-action, not runtime |
| “Fast approximate authorization” | provably insufficient — published `2^Ω(n)` lower bounds |

**Moat:** open standard + reference implementation · zero-`sorry` verified science · compounding fact rows from
human resolutions · category ownership via books, research and credentials.

---

## Slide 13 — Team

**Founder-led, research-native, already shipping.**

**Eduardo Perez Denadai — Founder.** Built the stack end to end: AISP (open standard, 15 controls, certification
tracks); Mjölnir Fleet; Mjölnir Decide; Mjölnir ML; the *Admission Calculus* research program (37-paper audited
core) and its zero-`sorry` Lean 4 corpus; four published *Safe AI Engineering* books.

Hiring with the round: 1–2 verification engineers · 1 platform engineer · 1 certification/audit lead · 1 enterprise
AE + 1 growth/SDR. Advisors: AI-safety evaluation, security audit, enterprise compliance.

ORCID 0009-0006-8464-826X · LinkedIn `/in/eduardo-perez-denadai-759172101` · X `@OptimalityAI`.

---

## Slide 14 — Ask

**$1.5M pre-seed · 18 months.** Engineering is productization for revenue; certification is a revenue line; GTM
gets a full third.

| Use of funds | Share | Amount |
| --- | --- | --- |
| Engineering (2 FTE; on-prem, receipts, verified components) | 30% | $450k |
| **GTM (1 AE, 1 growth/SDR, programs)** | **30%** | **$450k** |
| Certification ops (audit lead, mapping, first audits) | 18% | $270k |
| Founder | 10% | $150k |
| SOC 2 / security | 6% | $90k |
| Legal/IP + contingency | 6% | $90k |

**ARR bridge:** 4 accreditations × $45–60k ($180–240k) + 4–6 Fleet/Decide contracts × $24–48k ($100–280k) +
40–80 credentials × $500–1,000 ($20–80k) = **$300–500k ARR**.

Milestones: AISP-2 GA + first accredited enterprises · 4–6 paid deployments incl. one physical ROS 2 pilot ·
public benchmark and standards mapping.

> **Vision:** certified or refused becomes the default contract for autonomous systems.

---

## Slide 15 — Contact

**Let’s build the trust layer for autonomous systems.**

- Email: **eduardo@optimality.ai**
- Web: **www.optimality.ai**
- X: **@OptimalityAI**
- LinkedIn: **/in/eduardo-perez-denadai-759172101** · Company: **/company/optimality-ai**
- ORCID: **0009-0006-8464-826X**

Mjölnir Fleet · Mjölnir Decide · Mjölnir ML · AISP · Books · Research

© 2026 optimality.ai · All rights reserved.
