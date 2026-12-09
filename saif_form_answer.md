# SAIF form — “What does your company do? How does it relate to AI safety?”

Use this as the primary answer. It leads with the category, proves it with shipped products, explains the
safety mechanism concretely, reaches the whole portfolio (products + standard + books + research), covers
physical AI, and ends with an honest scope line that survives diligence.

---

optimality.ai builds the fail-closed decision layer for AI agents: every action is backed by a signed,
replayable certificate or refused — never guessed. Live products: **Mjölnir Fleet** (gates coding agents at
execution), **Mjölnir Decide** (typed rulings + Ed25519 receipts), **Mjölnir ML** (open source). We publish AISP
(AI Safety Protocol I & II) — an open AI-safety standard with 15 controls — and run its enterprise accreditation
and professional auditor credentials.

Probability-based "System One" guardrails such as TypeSafe's Jev (jev-1.13) score an action but cannot certify a
rule. Our algorithms abstain deterministically when knowledge is absent: missing, stale or contradictory evidence
triggers a mechanical refusal, preventing hallucination and epistemic-void failure modes. The same contract
extends to physical AI, where actions are irreversible.

We certify policy conformance — not semantic safety or legal compliance — and state that boundary explicitly;
that discipline is what makes the evidence trustworthy.

---

## Ultra-short variant (if the field is tight)

optimality.ai builds the fail-closed decision layer for AI agents: every action is backed by a signed,
replayable certificate or refused — never guessed. Live products: Mjölnir Fleet (gates coding agents at
execution), Mjölnir Decide (typed rulings + Ed25519 receipts), Mjölnir ML (open source). We publish AISP (AI
Safety Protocol I & II) — an open AI-safety standard with 15 controls — and run its enterprise accreditation and
auditor credentials. Probability-based "System One" guardrails such as TypeSafe's Jev (jev-1.13) score an action
but cannot certify a rule; our algorithms abstain deterministically when knowledge is absent, so missing, stale or
contradictory evidence mechanically refuses instead of hallucinating. The same contract extends to physical AI,
where actions are irreversible. We certify policy conformance — not semantic safety or legal compliance — and say
so explicitly.

---

## Why this wording maximizes the chance

1. **First sentence names the category** (“fail-closed, verifiable AI”; “certified or refused”) instead of
   describing research.
2. **Shipped, named products** (Fleet, Decide, ML) with the free API, PyPI, and live control plane — proof, not
   promises; SAIF funds early-stage teams, and “already built” de-risks execution.
3. **The safety mechanism is stated in their language**: computed (not discretionary) refusal, no model as
   decider, signed evidence, audit replay. It maps to their themes of alignment/interpretability, governance/compliance, and
   trust preservation.
4. **A concrete, fair competitor contrast**: TypeSafe's Jev (jev-1.13) is a probability-returning "System One"
   decision model — useful as one signal, but it cannot certify a rule. We output certificates, not scores. The
   comparison is specific enough to show market awareness and generous enough to stay credible.
5. **Portfolio breadth signals a company, not a feature**: products + open standard + certification +
   professional credentials + books + verified research = distribution and moat.
6. **Physical AI** hits SAIF’s interest in embodied risk and irreversible actions; keep it one paragraph, not a
   pivot.
7. **The honest scope sentence** (“policy conformance, not semantic safety, evidence truth, or legal
   compliance”) is a trust signal in diligence — it shows the founder knows the boundary, which is rare and
   persuasive to technical funds.
8. **No unsupported claims** (no P vs NP, no “100% safe”, no revenue figures) — nothing to walk back in the
   interview.

## Semantic safety vs policy conformance (the boundary, in interview language)

**Policy conformance** is a statement about the decision: *given these declared facts and this pinned policy,
the action is permitted (or must be asked/refused), and here is a receipt proving it.* It is decidable,
replayable, and true by construction relative to the policy and the facts. It does not claim the facts are true,
the policy is adequate, or the action is safe in the world.

**Semantic safety** is a statement about the world: *the action will not cause unacceptable harm.* It depends on
whether the evidence reflects reality (sensor truth, attestation integrity), whether the policy captures the
actual hazards (completeness and soundness of the rules), and whether the world model and dynamics behave as
assumed. It is not decidable from the decision alone, and no receipt can prove it.

The relationship is a chain, and each link is separately auditable:

1. **Evidence truth** — are the facts real, fresh, and from a trustworthy source? (Signatures, attestation,
   freshness windows. Unsigned evidence in Mjölnir earns a `declared` guarantee, never `certified`.)
2. **Policy conformance** — does the action follow the declared rules, provably? (This is what Mjölnir certifies:
   typed standing + receipt.)
3. **Semantic safety** — is the policy itself sound and complete for the real hazard, and is the world model
   faithful? (Established by the domain safety case: hazard analysis, validation, functional-safety evidence,
   human oversight of the `ask` band.)

Conformance is **necessary but not sufficient** for semantic safety. It becomes sufficient *relative to a safety
argument* once you add: a sound policy (conformance implies acceptable risk), true evidence, and coverage of the
situation. That is exactly why the receipt matters — it makes the assumptions explicit, so an incident reviewer
can tell which link failed: bad evidence, bad policy, or bad world model.

Useful analogy: a type-checked program is not a correct program, but it is the auditable layer that makes
correctness arguments possible. Conformance is the letter of the policy, checkably; semantic safety is the
spirit, argued by the safety case. We sell the checkable letter and publish the boundary.

## Interview follow-ups to prepare

- “Show me a receipt.” → run a Decide sample flow live (finance/stale-approval is the most vivid).
- “What happens when the model is wrong?” → the model may fill a fact, never cast the vote; contradictions
  refuse; ask-band routes to human.
- “Why won’t OpenAI/Anthropic do this?” → they optimize the model; this is the institution-facing decision and
  evidence layer, sold to the buyer who must prove conformance (security, risk, audit). It is complementary to
  any model.
- “Why certification?” → recurring revenue, auditor channel, and the standard makes our receipt the default
  evidence format.
- “How do you get to $300–500k ARR?” → 4 accreditations ($180–240k) + 4–6 Fleet/Decide contracts ($100–280k) +
  40–80 credentials ($20–80k); GTM is fully funded at 30% of the round.
- “What is not proven?” → semantic safety of the world model; that is why the certificate is scoped to policy
  conformance and paired with human oversight and functional-safety evidence.
