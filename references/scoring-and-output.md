# Scoring and output

## Two-axis evaluation

Keep usefulness and authority separate.

### Usefulness score: 0–100

- Relevance to the user's purpose: 30
- Signal-to-noise ratio: 20
- Timeliness and consistency: 20
- Distinctiveness versus other sources: 15
- Accessibility and language fit: 15

### Authority score: 0–100

- Proximity to the underlying event or data: 30
- Transparent ownership and methodology: 20
- Traceability/citations: 20
- Independent corroboration or institutional mandate: 20
- Clear dates, scope, corrections, and versioning: 10

### Automation readiness: label

- `A`: documented API, RSS/Atom, webhook, or reliable email feed;
- `B`: stable pages or newsletters that can be monitored with light processing;
- `C`: manual browsing, login, unstable pages, or restrictive access.

Never collapse these into one overall number. A high-usefulness community can remain low-authority and still belong in the discovery layer.

## Human-readable table

Use these columns unless the user asks for a shorter answer:

| Source | Primary role | Best for | Cadence | Access | Automation | Usefulness | Authority | Limitation |
|---|---|---|---|---|---|---:|---:|---|

Put the direct source link in the source name.

## Starter-stack selection

Choose the smallest set that covers distinct roles. Prefer sources with complementary information over several popular sources reporting the same events. Explain why each source earns a place.

Mark sources as:

- `Core`: check routinely;
- `Alert`: monitor for event-triggered changes;
- `Deep`: use for periodic research;
- `Optional`: useful for a narrow subtopic.

## Automation-ready YAML

```yaml
industry: "example"
region: "global"
language: ["zh", "en"]
generated_at: "YYYY-MM-DD"
sources:
  - name: "Source name"
    url: "https://example.com"
    primary_role: "primary-authority"
    ownership: "official"
    tier: "Core"
    topics: ["policy", "market-data"]
    cadence: "daily"
    access: "free"
    automation:
      grade: "A"
      rss: "https://example.com/feed.xml"
      api: null
      email: true
    scores:
      usefulness: 82
      authority: 95
    limitation: "Jurisdiction-specific and may lag intraday events."
    verified_at: "YYYY-MM-DD"
```

Use `null` for unknown automation endpoints. Never fabricate an RSS or API URL; include it only after opening or verifying it.

## Monitoring recipe

- Daily: launches, incidents, filings, policy changes, prices, recalls, or other high-velocity events.
- Weekly: practitioner discussion, adoption signals, newsletters, and competitive movement.
- Monthly: official statistics, research synthesis, standards, market structure, and source-quality review.

Adjust cadence to the industry's real velocity rather than forcing all sources into a daily brief.
