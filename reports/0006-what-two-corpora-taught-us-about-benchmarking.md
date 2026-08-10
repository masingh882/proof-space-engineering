# 0006 — What Two 200-Question Corpora Taught Us About Benchmarking

## Question

When an answerability percentage changes, how much of the change belongs to the system and how much belongs to the evaluation instrument?

## Observed behavior

Two experimental 200-question corpora produced materially different results:

| Evaluation set | Answerable results | Observed rate |
|---|---:|---:|
| Corpus A | 71 / 200 | 35.5% |
| Corpus B | 103 / 200 | 51.5% |

The released intelligence was the same. The Runtime generation was the same. Corpus construction was different.

The apparent answerability rate changed because the instrument changed. These are different evaluation sets, not a normalized benchmark curve and not an apples-to-apples release improvement. The result does not support comparing an early baseline directly with 51.5%, and SALARA refuses to publish 51.5% as an official Organizational Answerability number.

## Engineering lesson

A benchmark is an instrument, not a neutral pile of questions. Question form, coverage, strata, ambiguity, and sampling choices determine what it can measure. Changing those choices can move the headline even when the released intelligence and Runtime do not change.

An answerability benchmark needs:

- **fixed strata** that represent declared categories of reasonable organizational questions;
- **versioning** so methodology changes are visible rather than silently blended;
- **tuning and holdout separation** so development feedback is not confused with independent evaluation;
- **release-to-release comparison** using the same instrument version; and
- **methodology transparency** sufficient to interpret the number without disclosing protected cases.

## Correction

SALARA separated exploratory corpus results from an official benchmark. Corpus A and Corpus B remain engineering observations. Organizational Answerability now reports **Benchmark normalization in progress** until a versioned instrument can support a defensible headline rate.

The study also kept answerability distinct from paired-path evidence. Across the two experimental corpora, 400 paired executions were observed. Corpus A primarily demonstrated deterministic repeatability because its two execution constructions were compositionally equivalent. Corpus B supplied the reviewed direct-authoritative-contract-versus-signed-OIP-resolver/loader comparison, with 200 / 200 equivalent deterministic results. The total does not represent 400 independent path-equivalence tests, 400 unique questions, or 400 successful answers. A shared Answer Not Established result can be equivalent and still unanswerable.

## Measured result

The useful outcome was not a larger percentage. It was evidence that corpus construction materially affected the observed rate, followed by a decision not to overstate the result.

Future official release comparisons will require a fixed, versioned instrument with an explicit holdout method. Until then, the historical 35.5% and 51.5% figures remain tied to their distinct experimental sets; they do not form a normalized improvement curve.

## Disclosure boundary

This report does not publish actual questions, corpus contents or digests, holdout cases, or per-case results. Methodology can be transparent without making the protected evaluation material public.
