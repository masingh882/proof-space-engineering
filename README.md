# Proof Space — Engineering Record

## How SALARA got here

Proof Space shows where SALARA is now. This repository shows how it got there.

This is the durable public engineering history behind SALARA Proof Space, told through the Compass One reference tenant. It records questions, observed behavior, engineering lessons, bounded corrections, and measured results. It is an engineering lab record edited for public consumption—not marketing copy, source documentation, product API documentation, or an implementation guide.

The record is deliberately incomplete at the implementation level. It explains architectural decisions and evidence without publishing the material needed to reconstruct SALARA, its intelligence, its evaluation corpora, or its security controls. See the [claim register](CLAIMS.md) and [disclosure policy](DISCLOSURE-POLICY.md).

## The system under observation

**SALARA** is a system for compiling governed organizational knowledge into Organizational Intelligence that can be executed deterministically within an explicit authority boundary.

**Compass One** is the public reference tenant used by Proof Space. Its current released intelligence contains six knowledge areas, 202 governed declarations, 60 public Suggested Questions, and one released intelligence version. Those figures describe this release; they are not platform limits, typical tenant sizes, or permanent quantities.

**Proof Space** is the public evidence surface for observing how that released intelligence behaves. It exposes bounded, reviewable signals without exposing the implementation or underlying private evaluation material.

**Organizational Intelligence** is governed knowledge prepared for reliable use. A **governed answer** is an answer supported by released intelligence and produced within its authority. Retrieval can identify relevant source material. SALARA's problem is different: determining what the organization has actually established and whether that intelligence authorizes an answer.

## The engineering question

The central question is not merely whether a response sounds plausible. It is whether a reasonable question can reach the correct governed intelligence without the system exceeding what the organization has established. SALARA calls this **Organizational Answerability**.

If the released intelligence does not establish an answer, or the question cannot be resolved safely, the authoritative result is **Answer Not Established**. Refusal can therefore be correct. A valid paraphrase that fails to reach established intelligence is a language-access limitation; an unsupported authoritative answer is a truth-safety defect. The distinction matters.

## Knowledge CI/CD

Software has CI/CD. Guided Intelligence has Knowledge CI/CD.

> acquire → structure → govern → compile → validate → publish → activate → execute → replay

SALARA treats Organizational Intelligence as an engineered release rather than something that must be reconstructed from source material on every question. The sequence names public lifecycle stages, not an implementation schema or compiler recipe.

## Architecture in one view

SALARA's architecture evolved from governed assertions and deterministic question answering toward a portable, signed Organizational Intelligence Pack (OIP) executed by a Runtime cell. The control plane creates, governs, and releases intelligence. The OIP carries already-released executable intelligence. The Runtime cell executes only authorized intelligence and produces evidence that can be replayed.

This separation became necessary when an authoring/control-plane database availability incident prevented already-released intelligence from being resolved even though the intelligence itself had not changed. The lesson was architectural: released intelligence should not require the systems that authored it simply to continue executing.

The current production shadow observes an OIP path alongside the authoritative path. It never serves the public answer and has no automatic cutover. Its role is evidence gathering, not authority transfer.

The dependency-ordered [history](HISTORY.md) records the evolution. Dates will be added only as verified public release records are established.

## Current public state

| Signal | Current public result | Scope |
|---|---:|---|
| Suggested Question Health | **58 / 60** | 58 of 60 public Suggested Questions returned the expected governed answer in review. |
| Known False Authority | **0** | Known; reviewed validation. |
| Runtime AI Calls | **0** | Authoritative Runtime path; current Proof Space validation. |
| Execution Equivalence | **200 / 200** | Reviewed Corpus B. |
| OIP Shadow | **Live observation** | Never serves the public answer; no automatic cutover. |
| Organizational Answerability | **Benchmark normalization in progress** | No official headline percentage yet. |

Execution Equivalence and Organizational Answerability are different measures. Execution Equivalence asks whether two execution paths produced the same deterministic result. Organizational Answerability asks whether the user's question successfully reached the correct governed intelligence. A shared Answer Not Established result can count as execution-equivalent while remaining unanswerable. The 200 / 200 result is therefore not 100% accuracy, 100% answerability, or 200 successful user answers.

Historical answerability measurements exist, but they were taken on different evaluation sets. They are not a normalized benchmark curve and must not be read as apples-to-apples release improvement. The [benchmark record](benchmarks/README.md) explains why SALARA is normalizing the instrument before publishing an official rate.

## What has been proven

- The reviewed public Suggested Question set currently returns 58 expected governed answers out of 60; the remaining two fail closed.
- Reviewed validation has found zero known false-authority results within its stated scope.
- The authoritative Runtime path made zero runtime AI calls during current Proof Space validation.
- Two deterministic execution paths returned equivalent results for all 200 reviewed Corpus B cases.
- Already-released intelligence can execute without a live authoring/control-plane database when the required authorized local conditions are present.
- A signed OIP production shadow is collecting live comparative observations without serving public answers.

These are bounded claims. Their evidence bases and prohibited interpretations are recorded in [CLAIMS.md](CLAIMS.md).

## What has not been proven

- SALARA has not published a normalized Organizational Answerability percentage.
- The current results do not establish perfect accuracy, universal language coverage, or the absence of every possible truth-safety defect.
- Execution Equivalence does not establish answerability.
- Disconnected execution does not mean that every operational dependency disappears; it is qualified to already-released intelligence and the required local trust, activation, and runtime conditions.
- Production-shadow observation is not automatic authority transfer or proof of every production condition.

## Benchmark interpretation

Four signals are kept separate:

- **Organizational Answerability** measures whether reasonable language reaches the correct governed intelligence without crossing the authority boundary.
- **Suggested Question Health** checks a small, public, release-associated question set.
- **Truth Safety** looks for unsupported authoritative answers and safe failure behavior.
- **Execution Equivalence** compares deterministic results across two execution paths.

They answer different questions and are not interchangeable. Start with the [benchmarks index](benchmarks/README.md) for scope and methodology.

## Where to start

1. Read [Why SALARA Fails Closed](reports/0002-why-salara-fails-closed.md) for the authority boundary.
2. Read [From Database-Resolved Intelligence to a Portable Pack](reports/0003-from-database-resolved-intelligence-to-a-portable-pack.md) for the architecture.
3. Read [What Two 200-Question Corpora Taught Us About Benchmarking](reports/0006-what-two-corpora-taught-us-about-benchmarking.md) for measurement discipline.
4. Review the [Compass One V1 record](releases/compass-one-v1.md), [history](HISTORY.md), and [glossary](GLOSSARY.md).

## Building with AI

SALARA's development process uses distinct roles:

- Architecture and design partner: ChatGPT
- Implementation engineering: Codex
- Independent and adversarial review: Claude

The working sequence is architecture → implementation → independent challenge → rejection when warranted → bounded correction → re-review → freeze.

Built with AI. Designed not to depend on it. Built in public. Proven through disagreement.

No private transcripts, attack reproductions, or sensitive review material are published here.

## Corrections

Public issues, once the repository is published, are for documentation corrections. Code contributions are not accepted. Do not disclose sensitive security findings in a public issue. A dedicated private security-reporting channel has not yet been established.

The repository is currently a local review artifact and has not been published.
