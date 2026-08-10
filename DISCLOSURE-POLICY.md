# Public Disclosure Policy

This repository explains SALARA's engineering evolution without exposing the material needed to reconstruct the product, its governed intelligence, evaluation corpora, or security controls.

Two standing principles govern every publication:

> Explain the lesson, not the recipe.

> A number without its scope is a different number.

## Public

The following may be published at an architectural or methodological level:

- High-level SALARA, control-plane, OIP, and Runtime-cell architecture
- Suggested Question Health with its review scope
- Benchmark methodology and distinctions among signals
- The OIP milestone sequence
- Public-safe truth-safety categories
- The production-shadow concept and its non-authoritative role
- The AI-supported development and independent-review process
- Dependency-ordered engineering lessons

## Public with qualification

The following require an evidence boundary and prohibited interpretation wherever they appear:

- Known False Authority
- Runtime AI calls
- Execution Equivalence
- Historical answerability percentages
- Database-independent execution; disconnected-execution architecture only as a direction until dedicated public validation evidence is published
- The authoring/control-plane database availability incident
- Production-shadow observations
- Compass One counts that could be mistaken for platform limits

The [claim register](CLAIMS.md) supplies approved wording.

## Keep internal

The following are not public documentation material:

- Private keys, operator secrets, API keys, environment values, and database credentials
- OIP binary or content, pack digests, trust bundles, Activation Descriptor content, signing payloads, and cryptographic implementation recipes
- Evaluation corpora, holdout material, per-case results, corpus digests, and private timings
- Normalizer logic, stopword lists, compiler grammar, rule matching, parser weaknesses, exploit recipes, and unremediated security findings
- Assertion identifiers, tenant identifiers, correlation identifiers, result-digest values, ledger hashes, and private schemas
- Deployment identifiers, hosting function names or grouping, burn-in mechanics, asset bundling, and prebuilt bridge internals
- Internal logs, account information, private transcripts, and attack reproduction details

This list is a boundary, not a roadmap for future disclosure.

## Incident reporting and corrections

Once public, repository issues are for documentation corrections. Code contributions are closed and are not accepted. Do not disclose sensitive security findings in a public issue. No private security-reporting channel is named until one is actually established.

## Editorial test

Before publication, each passage should answer four questions:

1. Does it teach an architectural or measurement lesson?
2. Is every number accompanied by its scope?
3. Could the passage enable reconstruction, exploitation, or disclosure of private evidence?
4. Does it distinguish observed evidence from general proof?

If the third answer is yes, keep the detail internal. If any other answer is unclear, qualify or withhold the claim.
