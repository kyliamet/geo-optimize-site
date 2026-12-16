# Representative report structure

The skill should adapt its response to the repository and user request. A useful audit or implementation summary commonly contains:

## Outcome

A short explanation of what was audited or changed and the most important effect.

## High-impact findings

For each material finding:

- Affected route or file.
- Observable evidence.
- Why it matters for accurate discovery, extraction, or citation.
- Recommended or completed correction.
- Any factual input still required from the site owner.

## Changes made

Only for implementation requests: list the focused changes and connect them to the findings they address.

## Validation

Report checks actually performed, such as builds, tests, parsed JSON-LD and XML, route checks, rendered-page inspection, heading and canonical verification, or browser-console review. Do not claim checks that were not run.

## Remaining decisions

Call out crawler-policy choices, unsupported claims, deployment-dependent behavior, or owner-supplied facts that Codex should not decide by inference.

## Propagation observations

Include when the user requests downstream re-checking. Report one source-readiness state with supporting evidence and limitations. When queries run, include the engine, query, timestamp, expected and observed facts, cited URLs, comparison limitations, and state. A `site-fixed` result permits already authorized observations. Use `propagated` only for a comparable stale-to-correct transition with `crawl-signals-updated`. Follow the [propagation workflow](../references/propagation-checks.md) for all state and query rules.

## Platform visibility

Include when requested and record the property, platform surface, reporting window, available metrics, filters, and missing evidence. Keep these aggregate metrics distinct from observations about a specific fact in an engine response. Follow the [platform guidance](../references/platform-visibility.md).
