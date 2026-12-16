# Post-deployment propagation checks

Use this workflow only when the user asks whether a verified site correction has propagated to one or more AI search or answer engines.

## Define a comparable check

- Record the target engine, control query, locale or region when relevant, timestamp, expected verified fact, observed answer or quoted claim, and cited URLs.
- Reuse the same query and materially relevant settings for later checks when practical. Note any differences that weaken comparison.
- Treat each engine response as a time-stamped observation. Generated answers can vary without an underlying index change, so do not infer propagation from wording alone.

## Verify the source first

- Confirm the corrected fact is visible on the intended canonical pages and absent from crawlable metadata, structured data, feeds, and other public sources that should no longer contain it.
- For deleted pages, verify the intended HTTP status or redirect behavior, removal from sitemaps and internal links, and the absence of misleading canonicals or stale structured data. Do not redirect a removed URL to an irrelevant destination merely to avoid a `404` or `410`.
- Distinguish a deployed fix from submitted crawl signals. A sitemap update or reindex request is evidence of submission, not evidence that an engine processed it.
- If an intended source still exposes the superseded fact, report `source-not-fixed` with the affected URLs and evidence. This takes precedence over other source-readiness states. Stop propagation classification until the source is corrected; run a downstream query only if the user separately requests a time-stamped observation rather than a propagation conclusion.
- If no checked source exposes the superseded fact but access, authentication, rendering, or conflicting evidence prevents a defensible conclusion about the origin or intended canonical content, report `source-unverified` with the constraint. Do not use this state merely because a sitemap, feed, or other crawl signal is unavailable. Do not classify propagation; run a downstream query only if the user separately requests a time-stamped observation.

- Report the first matching source-readiness state for the overall check:
  - `source-not-fixed`: the origin or an intended crawl source still exposes the superseded fact, so downstream propagation cannot yet be assessed.
  - `source-unverified`: no checked source exposes the superseded fact, but available evidence cannot establish whether the origin or intended canonical content is corrected.
  - `site-fixed`: the origin is verified as corrected and no checked source exposes the superseded fact, but one or more intended crawl signals are stale or could not be verified as updated.
  - `crawl-signals-updated`: the origin and intended discovery signals are verified as corrected.

## Check downstream observations

- At `site-fixed`, continue with already authorized control queries and report the crawl-signal limitation. At `source-not-fixed` or `source-unverified`, run only separately requested time-stamped observations. Reserve `propagated` for `crawl-signals-updated` plus a comparable stale baseline and a verified corrected answer.
- Query only the engines the user named or authorized. Do not silently broaden the check to additional providers.
- Capture the answer, relevant quoted fact, cited URLs, and timestamp. Preserve a short excerpt only when needed to identify the stale claim.
- Compare facts and citations with the baseline when available. Describe any differences that make the baseline unsuitable for comparison.
- When downstream queries run, report the first matching observation state for each engine and query:
  - `engine-stale`: the engine still presents the disproven or superseded fact, or cites a removed source as supporting it.
  - `propagated`: source readiness is `crawl-signals-updated`, a comparable baseline presented the superseded fact or relied on the stale source, and the current observation reflects the corrected fact without relying on that source.
  - `current-observation`: the current engine response reflects the verified corrected fact without relying on the stale source, but the conditions for `propagated` are unmet. This includes a missing or already-correct baseline and a corrected answer while source readiness is `site-fixed`.
  - `unable-to-verify`: the evidence does not support any of the preceding states. Record the constraint, such as access, authentication, regional variation, or insufficient citation evidence.

## Keep actions bounded

- Never claim that the skill can force recrawling, purge an engine cache, or guarantee when a correction will propagate.
- Before provider-specific submissions or removal requests, verify current official provider documentation and obtain authorization for authenticated or externally mutating actions.
- Recurring monitoring requires an explicit cadence, stopping condition, target engines, and control-query set. Do not create an automation from a one-time check request.
- Report unresolved stale observations with evidence and the next provider-supported action, if one is verified and available.
