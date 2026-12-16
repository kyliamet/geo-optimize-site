# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project follows [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [1.1.0] - 2026-12-16

### Added

- Opt-in post-deployment propagation checks that distinguish a corrected origin from stale downstream engine answers.
- Evidence-based propagation states for comparable control queries and citations, reserving propagation for measured stale-to-correct transitions.
- Mutually exclusive source-readiness states for conclusive source failures, inconclusive origin verification, and stale or unverified crawl signals.
- A deleted pricing-page example covering source verification, engine observations, authorization boundaries, and monitoring limits.
- Optional AI visibility reporting from Google Search Console and Bing Webmaster Tools, with a combined pricing example.

### Changed

- Check effective crawler access at the CDN or WAF and account for Google's Search generative AI control when available.
- Continue authorized engine observations when the origin is verified and a crawl signal remains unverified. Keep the stricter evidence requirements for a propagation claim.
- Keep `llms.txt` optional for identified consumers or explicit requests.

## [1.0.0] - 2026-08-20

### Added

- Initial public release of the `geo-optimize-site` Codex skill.
- Audit guidance for page structure, crawlability, metadata, structured data, sitemaps, crawler policy, `llms.txt`, images, and internal links.
- Implementation safeguards against invented claims, unsupported schema, and accidental product changes.
- Validation guidance covering project checks, rendered pages, JSON-LD, sitemaps, routes, assets, and final-diff review.
- Codex interface metadata, usage examples, contribution guidance, and security policy.

[Unreleased]: https://github.com/kyliamet/geo-optimize-site/compare/v1.1.0...HEAD
[1.1.0]: https://github.com/kyliamet/geo-optimize-site/compare/v1.0.0...v1.1.0
[1.0.0]: https://github.com/kyliamet/geo-optimize-site/releases/tag/v1.0.0
