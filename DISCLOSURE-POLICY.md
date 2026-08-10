# Public Engineering Standard

This repository documents SALARA's engineering evolution at the architectural, methodological, and evidence level.

Its purpose is to make the work understandable and independently scrutinizable without turning the public record into an implementation guide. Implementation details, private evaluation material, operational information, and security-sensitive material remain outside this repository.

Two principles guide everything published here:

> **Explain the lesson, not the recipe.**

> **A number without its scope is a different number.**

## What we publish

The public engineering record may include:

- Architectural concepts and how they evolved
- Measured engineering results and their scope
- Benchmark methodology and evaluation principles
- Released capability milestones
- Failures, rejected approaches, and the lessons that followed
- Truth-safety concepts and fail-closed behavior
- Production-validation concepts and observed results
- Current limitations and open engineering questions
- The role of AI in SALARA's development and review process

The objective is not to present a perfect development history. Corrections, rejected freezes, benchmark changes, and unresolved limitations are part of the record.

## What requires qualification

Some findings are meaningful only when their evidence boundary travels with them.

Examples include:

- Known False Authority
- Runtime AI Calls
- Execution Equivalence
- Historical answerability measurements
- Database-independent execution
- Production-shadow observations
- Compass One counts and evaluation results

For these claims, the repository states what was measured, under what conditions, and what the result does **not** establish.

The current approved language for major claims is maintained in the [Public Claim Register](CLAIMS.md).

## What remains outside the public record

This repository does not publish material whose primary value would be reproducing SALARA's implementation, exposing private evaluation evidence, revealing operational details, or weakening security boundaries.

That includes implementation-specific mechanics, private evaluation material, credentials and operational configuration, security-sensitive details, and internal evidence that is not necessary to understand the engineering lesson.

This boundary is intentional. The goal is transparency about **what was built, what was observed, and why the architecture changed** — not publication of the machinery required to reproduce it.

## Corrections

Public issues may be used for documentation corrections.

Code contributions are not accepted through this repository.

Do not disclose sensitive security findings in a public issue.

## Before we publish a claim

Every addition to this engineering record should answer four questions:

1. **What engineering lesson does this teach?**
2. **Is every measurement accompanied by its scope?**
3. **Does the passage distinguish observed evidence from a broader claim?**
4. **Can the lesson be explained without publishing implementation or security-sensitive detail?**

If the evidence cannot support the wording, we qualify the claim.

If the lesson cannot be explained safely, we keep the detail internal.
