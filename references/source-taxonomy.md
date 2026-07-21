# Source taxonomy

Use source roles to prevent a list of many websites that all repeat the same news.

## Core roles

| Role | Question answered | Typical sources | Common failure |
|---|---|---|---|
| Launch discovery | What is newly appearing? | product directories, app stores, launch boards, catalogs | promotional noise |
| Builder/adoption signal | What are practitioners building or adopting? | code repositories, package registries, job data, procurement data | popularity mistaken for quality |
| Practitioner discussion | What are insiders debating early? | forums, communities, specialist social channels | rumor and groupthink |
| Aggregation | What changed across many sources? | news aggregators, curated newsletters, dashboards | duplicated or unattributed stories |
| Primary authority | What officially happened? | regulators, standards bodies, filings, company announcements, original research | authoritative but slow or narrow |
| Verification/data | Do the numbers and scope hold up? | official statistics, databases, datasets, registries, independent tests | lag, methodology changes |
| Interpretation | Why does it matter? | trade press, analysts, researchers, specialist journalists | paywalls and conflicts of interest |
| Event/network | Who is shaping the field? | conferences, associations, working groups, calls for papers | event marketing |

## Source-level labels

Assign exactly one primary role and zero or more secondary roles. Also label ownership:

- `official`: regulator, standards body, official registry, company primary announcement;
- `independent`: editorial or research organization not controlled by the subject;
- `community`: user-generated or volunteer-curated;
- `commercial-data`: proprietary data or analysis vendor;
- `aggregator`: republishes or links material from others.

Do not describe `community`, `commercial-data`, or `aggregator` as authoritative without claim-specific justification.

## Industry risk levels

### Low risk

Examples: creative tools, consumer products, entertainment trends. Automated summaries may lead; retain original links.

### Medium risk

Examples: business operations, competitive intelligence, cybersecurity triage. Require dates, scope, and primary-source links for actions.

### High risk

Examples: medical, legal, investment, public safety. Use the map for discovery and reading navigation only. Prioritize official material and professional review.

## Regional balance

For a regional request, include local official sources and local practitioner signals, plus global sources that materially affect the industry. Do not substitute global English-language coverage for jurisdiction-specific rules or market data.
