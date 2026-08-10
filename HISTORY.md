# Engineering History

This history is dependency-ordered rather than date-ordered. Dates will be added only when they are supported by approved public release records. The recurring editorial frame is: question, observed behavior, engineering lesson, correction, measured result.

## 1. Documents became governed assertions

**Question.** How can organizational documents become something a system may answer from authoritatively?

**Observed behavior.** Source material carried useful statements, but document presence alone did not establish the scope, authority, or release state of an answer.

**Engineering lesson.** Organizational knowledge needs explicit governance before execution.

**Correction.** SALARA represented reviewed knowledge as governed declarations and released it as Organizational Intelligence.

**Measured result.** Compass One V1 now contains 202 governed declarations across six knowledge areas.

## 2. Deterministic question answering

**Question.** Could an authoritative path produce repeatable answers without improvising at runtime?

**Observed behavior.** Open-ended generation made authority and replay difficult to bound.

**Engineering lesson.** The authoritative answer path needed deterministic semantics.

**Correction.** A deterministic Runtime was established around released governed intelligence.

**Measured result.** Current Proof Space validation observes zero AI calls on the authoritative Runtime path.

## 3. First natural-language baseline

**Question.** How often could early natural-language questions reach intelligence that already established an answer?

**Observed behavior.** Early NLQA measurements were approximately 4.5–4.8% on their evaluation set.

**Engineering lesson.** Truth safety and language access are separate problems; preserving authority does not guarantee that varied phrasing will resolve.

**Correction.** Language access became an explicit engineering surface.

**Measured result.** This figure is historical context only. It came from a different evaluation set and is not part of a normalized benchmark curve or an apples-to-apples release comparison.

## 4. Generalized Question Compiler

**Question.** Could more question forms reach governed intelligence while retaining deterministic authority?

**Observed behavior.** Narrow language patterns failed safely but left established intelligence inaccessible.

**Engineering lesson.** Language coverage had to broaden without converting ambiguity into authority.

**Correction.** The question-compilation layer was generalized at a public-safe architectural level.

**Measured result.** A frozen V1/P0-5 evaluation recorded 94/580, or 16.2%. It used a different evaluation set, so it is not a normalized improvement point and is not apples-to-apples with other historical figures.

## 5. Deterministic value reasoning

**Question.** How should supplied values and lookup forms be handled when exactness affects authority?

**Observed behavior.** Ambiguous supplied values, approximations, and multiple possible matches could make a plausible response exceed what was established.

**Engineering lesson.** Value reasoning requires deterministic handling of ambiguity and exactness.

**Correction.** Value-oriented reasoning was brought under the same governed, fail-closed semantics.

**Measured result.** Interrogative and value-lookup access improved, while unresolved forms continued to fail closed.

## 6. Truth-safety corrections

**Question.** Which failures are acceptable, and which violate the authority boundary?

**Observed behavior.** Missing premises, unsupported negation, insufficient authority, multiple matches, and inappropriate approximation could create risk.

**Engineering lesson.** Failure to answer a valid paraphrase is a language limitation; an unsupported authoritative answer is a truth-safety defect.

**Correction.** Public-safe truth-safety probes and explicit Answer Not Established outcomes were incorporated into review.

**Measured result.** Known False Authority remains 0 within reviewed validation—not a claim of perfect accuracy or absence of every possible defect.

## 7. Answerability became measurable

**Question.** How should language access be measured without confusing it with truth safety or release health?

**Observed behavior.** A single headline rate hid differences among question sets and measurement purposes.

**Engineering lesson.** Organizational Answerability requires its own versioned instrument.

**Correction.** Answerability, Suggested Question Health, Truth Safety, and Execution Equivalence were separated.

**Measured result.** Historical figures remain qualified. Benchmark normalization is in progress.

## 8. Control-plane availability incident

**Question.** Should released intelligence remain executable when its authoring systems are unavailable?

**Observed behavior.** Proof Space could not resolve already-released intelligence when the authoring/control-plane database hit an operational quota. The intelligence itself had not changed.

**Engineering lesson.** Released intelligence should not require the systems that authored it simply to continue executing.

**Correction.** The architecture separated authoring and release from portable execution.

**Measured result.** Already-released intelligence can execute without a live authoring/control-plane database when required authorized local conditions are present.

## 9. Organizational Intelligence Pack — OIP-0

**Question.** Could a portable release artifact carry executable intelligence with deterministic identity?

**Observed behavior.** Independent review found a release-time timestamp that caused identical intelligence releases to produce different pack identities.

**Engineering lesson.** A portable, bounded release artifact needs an identity determined by the released intelligence rather than incidental release-time variation.

**Correction.** The proposed freeze stopped. The release was corrected so identical intelligence produced identical pack identity under the same release rules.

**Measured result.** OIP-0 established deterministic pack identity as the foundation for later trust and activation work. Pack contents, formats, and identity values remain internal.

## 10. Runtime execution from the pack — OIP-1A

**Question.** Could the deterministic Runtime execute from the pack without changing answer semantics?

**Observed behavior.** A new loading path could diverge even if it carried the same released intelligence.

**Engineering lesson.** Portability is only useful if deterministic semantics remain equivalent.

**Correction.** OIP-1A connected the pack resolver/loader to the same Runtime semantics.

**Measured result.** Offline comparison later observed 200 / 200 equivalent deterministic results on reviewed Corpus B. This measures path equivalence, not accuracy or answerability; shared Answer Not Established outcomes can be equivalent and still unanswerable.

## 11. Signed activation — OIP-1B

**Question.** How should a Runtime cell know which released intelligence is authorized?

**Observed behavior.** Portable execution without explicit activation would blur possession and authority.

**Engineering lesson.** A pack must be both available and authorized before use.

**Correction.** OIP-1B added signed activation at the architectural level.

**Measured result.** Runtime cells can distinguish authorized released intelligence without publishing signing internals.

## 12. Durable local evidence — OIP-1C

**Question.** Can execution remain reviewable when it is locally performed?

**Observed behavior.** Portability without durable evidence would weaken operational review.

**Engineering lesson.** Disconnected execution still needs evidence and replay.

**Correction.** OIP-1C added durable local evidence at a public-safe level.

**Measured result.** Executions can contribute to an Operational Ledger and replay process without publishing private records or mechanics.

## 13. Pack authenticity — OIP-1S

**Question.** How can the Runtime determine that an intact pack came from an authorized release source before execution?

**Observed behavior.** Integrity and authenticity solve different problems. Integrity establishes that released bytes are unchanged; it does not by itself establish that their source is trusted.

**Engineering lesson.** The Runtime needs both unchanged released bytes and evidence that the pack came from an authorized release source.

**Correction.** OIP-1S added the authenticity check at the public architectural level, before execution.

**Measured result.** The trust side of the released-intelligence chain was closed without publishing signature payloads, key identifiers, trust structures, or verification mechanics.

## 14. Production shadow — OIP-1D

**Question.** How can the portable path be observed under production conditions without silently changing authority?

**Observed behavior.** Offline equivalence alone could not characterize live operating conditions.

**Engineering lesson.** Observation and cutover must be separate decisions.

**Correction.** OIP-1D introduced a production shadow that never serves the public answer and has no automatic cutover.

**Measured result.** Signed OIP shadow observation is live.

## 15. Benchmark correction

**Question.** Did a higher answerability result demonstrate a release improvement?

**Observed behavior.** Corpus A measured 71/200 (35.5%); Corpus B measured 103/200 (51.5%) using the same released intelligence and Runtime generation but different corpus construction.

**Engineering lesson.** The benchmark instrument materially affects the measured rate.

**Correction.** SALARA declined to publish 51.5% as an official Organizational Answerability rate and began normalization around fixed strata, versioning, and tuning/holdout separation.

**Measured result.** These historical figures come from different evaluation sets. They are not a normalized benchmark curve and do not show apples-to-apples release improvement.

## 16. Current state

Compass One V1 has six knowledge areas, 202 governed declarations, 60 public Suggested Questions, and one released intelligence version. Suggested Question Health is 58/60 in review. Known False Authority is 0 within reviewed validation. The authoritative Runtime path records 0 runtime AI calls in current Proof Space validation. Reviewed Corpus B records 200 / 200 Execution Equivalence, which is path agreement rather than 100% accuracy or answerability. The signed OIP production shadow is in live observation, and Organizational Answerability benchmark normalization remains in progress.
