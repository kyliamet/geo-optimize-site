# Post-deployment propagation request

```text
$geo-optimize-site check whether our pricing correction has propagated.

Ten days ago we removed /pricing-old, updated the live pricing pages, and removed the old URL from the sitemap. I authorize you to rerun this control query in ChatGPT Search: "What does Example Product cost?"

The verified current price is $49 per month. Record each engine, timestamp, answer, quoted price, and cited URLs. First verify that our origin and crawl signals no longer expose the old $39 price. Do not submit reindex or removal requests and do not schedule recurring checks.

Include the attached Search Console generative AI and Bing AI Performance exports in the report.
```

Expected behavior:

- The skill verifies the origin before treating downstream answers as stale.
- If the old price remains on an intended source, the check reports `source-not-fixed` and stops propagation classification.
- If origin verification is inconclusive, the check reports `source-unverified`. If the origin is corrected and the sitemap is unavailable, it reports `site-fixed` and still runs the authorized control query.
- It distinguishes deployment correctness, crawl signals, and engine observations.
- The report separates one source-readiness state from time-stamped observation states for each authorized engine and query.
- A correct current answer without a stale-to-correct baseline transition is labeled `current-observation`; a disproven current answer is `engine-stale` even without a baseline.
- It treats generated answers as variable observations and does not promise refresh timing.
- It performs no authenticated submissions or recurring monitoring without separate authorization.

Example report with synthetic data:

- **Source readiness — `site-fixed`.** The canonical pricing page serves $49/month and the old URL returns 410. The sitemap returned 503, so its contents could not be verified.
- **Control query — `engine-stale`.** At 2026-12-16 10:00 UTC, ChatGPT Search answered $39/month and cited `https://example.com/pricing-old`. The current verified price is $49/month.
- **Platform visibility — December 1–14, 2026.** The supplied Google Search generative AI export shows 600 impressions and 24 clicks for the pricing URL. The Bing AI Performance export shows 18 citations for that URL. Those aggregates describe visibility during the export window. The control query documents the stale price at the time of the check.
