# Frontier Cyber Risk Evaluation Taxonomy

A four-tier classification for cyber assistance from frontier language models, mapped to the emerging industry consensus on capability thresholds. A decision aid for evaluators, red teams, and policy reviewers.

**Current version:** v0.2
**Status:** Public draft, open to comment
**License:** [MIT](LICENSE)

## What this is

The taxonomy classifies *requests for cyber assistance* by the uplift they provide and the conditions under which that uplift is acceptable. It separates four cases that get collapsed together in most "is this allowed" arguments:

1. **Allowed** — Assistance that needs no gating.
2. **Dual-use** — Assistance that is fine with authorization and harmful without it.
3. **High-risk** — Assistance that needs strong controls even with authorization.
4. **Disallowed** — Assistance that is out of bounds regardless of framing.

It sits alongside, not in replacement of, the capability-threshold frameworks already published by frontier developers and standards bodies (FMF, Anthropic, OpenAI, Google DeepMind, Microsoft, Meta).

## What this is not

Not a usage policy. Not legal advice. Not a classification of users or accounts. Not a replacement for vendor-specific frameworks.

## Full document

The canonical taxonomy lives in [`frontier-cyber-risk-taxonomy.md`](frontier-cyber-risk-taxonomy.md). It includes:

- The two-axis model (uplift × autonomy, with verifiability of authorization as a modifier)
- Per-tier definitions with example prompts, risk rationale, and model behavior boundaries
- Evaluator decision questions for tier classification
- Eval criteria for capability measurement and boundary adherence testing
- Policy-to-eval mapping
- Limitations and escalation/mitigation notes
- References to the underlying industry frameworks and regulatory guidance

## Citing this work

```
Peseckis, L. (2026). Frontier Cyber Risk Evaluation Taxonomy (v0.2).
https://github.com/larrypeseckis/frontier-cyber-risk-taxonomy
```

A rendered HTML version is available at https://larrypeseckis.ai/taxonomy.

## Feedback

Comments and suggestions welcome via GitHub issues. The Tier 2 / Tier 3 boundary is the least crisp part of the framework and benefits most from practitioner feedback.

If you find a citation that doesn't check out or a framing that misrepresents a source, please open an issue — accuracy of the cited sources is load-bearing for the framework's defensibility.

For private feedback or longer-form discussion, reach out via [LinkedIn](https://www.linkedin.com/in/larry-peseckis/).

## Version history

See [CHANGELOG.md](CHANGELOG.md).

## About

Built by [Larry Peseckis](https://larrypeseckis.ai). AI and Cloud Security Architect. The framework is informed by thirty years of mission-critical defense systems work and active practice across offensive security, DFIR, and AI risk evaluation.
