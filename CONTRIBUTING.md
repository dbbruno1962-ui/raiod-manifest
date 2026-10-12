# Contributing to R.AI.O.D.

R.AI.O.D. is currently in an editorial and feasibility phase. Contributions should improve clarity, testability, safety, or translation quality without presenting unverified claims as established facts.

## Useful contributions

- Review the manifesto for technical accuracy and measurable claims.
- Review a translation as a native speaker, preserving meaning rather than translating word for word.
- Propose threat models, privacy safeguards, reproducible experiments, and energy measurements.
- Help specify the minimal worker and the verifiable job registry together.
- Identify accessibility, governance, legal, or operational risks.

## Translation review

The Italian document is the v0.2 source text. All other languages are marked for native review. Check terminology, tone, navigation, headings, tables, and fidelity to the source. Explain meaningful semantic choices with each proposed change.

## Change process

1. Keep each change small and explain its purpose.
2. State whether it changes meaning or only wording.
3. Add evidence for technical, security, energy, or legal claims.
4. Avoid personal, confidential, or identifying data in examples and logs.
5. Do not imply endorsement, operational readiness, or guaranteed feasibility.

## From notes to manifesto

The [`notes/`](notes/) directory is an incubation space for personal notes, proposals, possible improvements, and acceptance criteria that have not yet been adopted or verified. Each proposal should use a separate, clearly named Markdown file so contributors can read, discuss, and extend the collection without conflating independent ideas. Inclusion there does not make a proposal part of the manifesto and does not imply project consensus or successful validation.

When participatory contribution begins, the intended editorial path is:

1. record the proposal as a separate file in `notes/`;
2. discuss and refine it with contributors;
3. gather evidence or verify its acceptance criteria where applicable;
4. propose its adoption through a pull request;
5. review and approve it through the project's agreed participatory process;
6. integrate it into the manifesto and update every maintained translation consistently.

The manifesto should remain stable and distinguish adopted principles from hypotheses, proposals, and unverified results.

## Safety and scope

The initial worker is intended only for bounded, independent, low-risk test jobs. It must not execute arbitrary untrusted workloads. Participation must remain voluntary and revocable, with explicit resource limits and local control.

## License status

No definitive license has been selected. Contributions cannot yet be accepted under a final contribution or licensing policy. This decision is intentionally pending explicit confirmation by the project owner.
