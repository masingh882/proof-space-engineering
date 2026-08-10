# 0003 — From Database-Resolved Intelligence to a Portable Pack

## Question

Should already-released intelligence require the systems that authored it simply to continue executing?

## Observed behavior

Proof Space could not resolve already-released intelligence because the authoring/control-plane database hit an operational quota. The governed intelligence itself had not changed, yet its execution remained coupled to a system whose role was authoring and control.

This was not treated as vendor blame. It exposed an architectural dependency: a release was not operationally independent of the system that created it.

## Engineering lesson

Released intelligence should not require the systems that authored it simply to continue executing.

SALARA separated three responsibilities:

> control plane → creates, governs, and releases

> Organizational Intelligence Pack → carries released executable intelligence

> Runtime cell → activates and executes authorized intelligence

The OIP is not a copy of an authoring database. It is a bounded release artifact for already-governed intelligence. The Runtime cell does not acquire authority merely by possessing it; activation remains explicit.

## Correction

The architecture advanced through portable packaging, Runtime execution from the pack, signed activation, durable local evidence, pack authenticity, and production shadow.

One proposed deterministic-pack freeze was rejected during independent review. A release-time timestamp caused identical intelligence to produce different pack identities. That meant identity reflected incidental build time rather than only the released intelligence. The freeze stopped, the timestamp dependency was corrected, and the bounded change returned to review.

The principle is simple: identical released intelligence must have reproducible identity under the same release rules. Independent challenge is part of the engineering control, not a ceremonial approval step.

## Measured result

Already-released intelligence can execute without a live authoring/control-plane database when the authorized pack, activation material, Runtime, and required local evidence conditions are present.

In an offline comparison on reviewed Corpus B, the direct authoritative contract path and the signed OIP resolver/loader path fed the same deterministic Runtime semantics and produced 200 / 200 equivalent results. No live database participated in that comparison.

That result measures Execution Equivalence, not answerability or accuracy. If both paths return Answer Not Established for the same case, they are equivalent even though the question was not answered.

A signed OIP production shadow is now in live observation. It never serves the public answer and has no automatic cutover.

## Disclosure boundary

This report omits the database vendor, account information, internal logs, pack contents and format, pack digests, signature internals, and activation material. The public subject is the dependency and its architectural correction, not an implementation recipe.
