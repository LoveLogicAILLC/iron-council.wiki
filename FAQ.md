# FAQ

## Why adversarial? Why not just ask the model?

A single model reviewing its own plan is sycophancy theater — it will
agree with itself politely. The council exists because a plan that hasn't
survived its strongest objection hasn't been reviewed at all. The sealed
openings are the mechanism: neither chair sees the other before committing,
so the second chair can't anchor on the first.

## Is this just "two AIs chatting"?

No. The protocol has teeth: triage with a cost gate, commit-then-reveal
openings, new-objections-only rebuttals, an endorsed steelman swap, forced
quantified commitments every round, a 3-round hard cap, verbatim dissent in
every decision, and a falsifiable prediction for the calibration log. Remove
any one and it degrades into theater — which is why they're all mandatory.

## What does "vacuous-council rule" mean?

If no objection survives the three rounds, the session is flagged
**low-confidence**, not celebrated. Agreement must be earned through
survived attacks. A council that agrees too easily is a finding about the
council, not the question.

## Why does every decision carry the correlation caveat?

Because both chairs are 2026-era models trained on largely overlapping web
corpora. Their agreement is weak evidence. The value of the council is in
the *objections raised*, not the consensus reached — and the caveat keeps
that honest in every verdict.

## Can I use a different second chair?

Yes. The protocol doesn't care who the second chair is — Grok, another
model, a human red-teamer. What matters: they get the BRIEF only (never
your take) until both commit, they default to counter-side, and they have
no actuator rights. The runner's `--simulate` mode lets you exercise the
protocol with a stand-in before wiring a live chair.

## Does the council make decisions?

No. It is advisory. The second chair argues, the chair decides, the human
acts. The council has no actuator rights by design — it cannot execute,
notify, or change anything. Its output is a DECISION.md with a verdict,
dissent, confidence, and a prediction. What happens next is the human's call.

## What has it actually decided?

- Killed a product build (FREESTREAM MVP — verdict: park it, run two cheap
  verifications first).
- Arbitrated infrastructure placement (Forge bridge host).
- Currently arbitrating the company's multiplayer-AI strategy
  (`sessions/multiplayer-demo/`).
