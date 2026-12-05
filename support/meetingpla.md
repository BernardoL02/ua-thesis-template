#### 1. Confirm the change of direction from the original proposal

The thesis started as a decentralised PPA using FL and XAI, built on per-device behavioural baselines. Chapter 2 now argues that "normal is not acceptable," treats federated designs as not a gap, and makes local processing a requirement rather than a contribution. Professor Barraca should explicitly approve this, because it changes what the thesis contributes.

- Does he agree that the contribution is now judging flows for the person under observational uncertainty, and that FL and anomaly detection are at most components (or dropped)?
- Does the change require updating the formal proposal, the title or any document already submitted to the department?
- Is he comfortable with the thesis being about the user rather than traffic analysis, given his networks/security background? Expect some pull towards the inference side.

#### 2. Is "observational uncertainty" strong enough to be the core of the thesis?

This is your sharpest claim (the difference from ARIEL: uncertainty about the *flow*, not just the user). It's also where an examiner will push hardest, so test it on him first.

- Does he accept the distinction between preference uncertainty and observational uncertainty as a real research problem, and not just a limitation dressed up as one?
- Where will ground truth come from? To check whether a judgement under partial evidence was right, you need flows whose real recipient, purpose and data type you know. Is that through TLS interception on testbed devices, instrumented apps, or vendor documentation?
- How stable is recipient identification likely to stay? DoH, Encrypted Client Hello and CDN fronting all erode SNI/DNS visibility. Is "recipient usually known" safe to assume for the devices you'll test?

#### 3. Is three RQs realistic for a master's timeline?

RQ1 (elicitation), RQ2 (judgement method) and RQ3 (explanation plus a user study) are each a thesis-sized piece of work. Agree on what to cut before you're committed.

- Can RQ1 be scoped down to "adapted from existing methods" with no evaluation of its own, so that RQ2 and RQ3 carry the thesis?
- Which preference dimensions are actually in: recipient, purpose, data type, and context (TV on/off, occupancy)? Context means Home Assistant integration, which adds engineering.
- What is the minimum working system he'd accept? For example, one or two devices (the smart TV as the running example) instead of a general assistant.

#### 4. Evaluation design: testbed and user study

The setting was decided on 23 Nov, but the details are what make or break it, and ethics approval takes time.

- Which real devices are available in his lab (ideally a Samsung or LG TV, to reproduce the ACR case), and can the router/ntop setup run there?
- How will you measure "calibrated trust"? Kim et al. 2024 suggests stated uncertainty *lowers* confidence, so the study needs stimuli where the assistant is sometimes wrong. Otherwise the uncertainty condition just looks worse.
- What sample size and recruitment are realistic, does UA require ethics approval for an online or lab study, and how long does that take?

#### 5. Chapter 2 status and citation risks

The plan is solid, but some things are still unresolved and he should see them before you write the prose.

- Several key claims rest on preprints (Khatun 2026, the Zhang 2025 SoK, Cruz 2023, Liu 2026). Is he fine citing them as indicative, or should the argument avoid depending on them?
- You keep older papers on purpose (Aretha 2020, HomeSnitch 2019, IoT Inspector 2020, Nissenbaum 2004) even though the rest of the review is 2021 onward. Does that rationale convince him? Also, he previously said the core papers weren't enough. Is the current set enough now?
- Format: does he want the comparison tables kept in the final chapter, or turned into prose? And should the introduction carry the RQs and contributions now, or wait until the design is fixed?