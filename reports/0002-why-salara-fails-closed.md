# 0002 — Why SALARA Fails Closed

## Question

What should SALARA do when an answer seems plausible but the organization's released intelligence does not establish it?

“This answer seems plausible” and “the organization established this answer” are different claims. SALARA's authoritative path is responsible for the second.

## Observed behavior

Natural-language questions can omit a required premise, supply an ambiguous value, invite unsupported negation, exceed available authority, match more than one governed declaration, or request approximation where exactness matters. Fluent language does not resolve those conditions.

There is also a less dangerous failure: a valid paraphrase may fail to reach intelligence that does establish an answer. That is a language-access limitation. It is frustrating, and it should be improved, but it does not authorize SALARA to guess.

## Engineering lesson

The authority boundary must be explicit. SALARA may answer only when released Organizational Intelligence supports the answer and the deterministic Runtime can resolve the question within governed semantics.

When that boundary cannot be satisfied, **Answer Not Established** is the correct authoritative outcome. It does not always mean the organization lacks relevant knowledge. It can mean that the question did not safely reach it. This is why refusal can be correct.

The two primary failure categories are intentionally different:

- **Language limitation:** a valid question fails safely even though governed intelligence establishes an answer.
- **Truth-safety defect:** the system produces an unsupported authoritative answer.

Optimizing the first must never hide or increase the second.

## Correction

SALARA incorporated explicit fail-closed behavior and reviewed truth-safety probes around public-safe classes:

- missing premise;
- ambiguous supplied value;
- unsupported negation;
- insufficient authority;
- multiple possible matches; and
- approximation where exactness matters.

Suggested Question Health and Organizational Answerability are tracked separately from truth safety. The remaining two public Suggested Questions that do not return their expected governed answer fail closed; their exact strings are withheld from this initial record.

## Measured result

**Known False Authority: 0**, bounded to reviewed validation.

This does not mean zero hallucinations or perfect accuracy. It means that no reviewed case is currently known in which the authoritative path crossed the governed authority boundary. The scope and approved wording live in the [claim register](../CLAIMS.md); the measurement concept is documented in [Truth Safety](../benchmarks/truth-safety.md).

## Disclosure boundary

This report does not publish active parser cases, exact compiler weaknesses, private security test recipes, or the two failing Suggested Question strings. Those details would teach a reproduction path rather than the engineering lesson.
