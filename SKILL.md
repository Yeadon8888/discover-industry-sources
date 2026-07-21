---
name: discover-industry-sources
description: Discover, verify, classify, and rank the best continuously useful information sources for any industry. Use when the user supplies an industry or niche and wants its equivalents of Product Hunt, GitHub Trending, Hacker News, specialist aggregators, official sources, databases, newsletters, communities, RSS feeds, APIs, or an automation-ready source map for monitoring and daily briefings. Also use for Chinese requests such as “找行业信息源”, “梳理行业媒体”, “这个行业有哪些权威网站”, or “找到某行业的 PH/HN/GitHub Trending”。
---

# Discover Industry Sources

Turn an industry name into a small, defensible source system. Find sources by the role they play, verify that they are current, and return a starter stack that can feed later monitoring or briefing workflows.

Read [references/source-taxonomy.md](references/source-taxonomy.md) before researching. Read [references/scoring-and-output.md](references/scoring-and-output.md) before ranking or drafting the result.

## Accept the request

Extract these inputs when supplied:

- industry or niche;
- region or jurisdiction;
- user role and purpose;
- language;
- desired number of sources;
- monitoring cadence;
- whether the result should prioritize news, business opportunities, research, regulation, products, or practitioner discussion.

Do not block on missing preferences. Default to the user's likely region, Chinese output, 8–12 shortlisted sources, global plus regional coverage, and a balanced source map. State material assumptions in one line.

If the industry is broad, divide it into at most five monitoring themes before searching. For example, split “新能源汽车” into policy, batteries, vehicle launches, supply chain, and sales/adoption.

## Research workflow

### 1. Translate the user's AI examples into source roles

Treat the familiar AI sources as role archetypes, not mandatory websites:

- Product Hunt → new product and launch discovery;
- GitHub Trending → builder activity and adoption signal;
- Hacker News → practitioner discussion and early weak signals;
- AIHot or similar → convenient localized aggregation.

For the target industry, search for equivalents of each applicable role. Then add primary authority and verification sources; do not merely find four lookalike aggregators.

### 2. Build the candidate landscape

Use current internet research. Search in both the requested language and English when useful. Generate multiple query families rather than relying on one search wording:

- industry + news / trends / intelligence / database / statistics;
- industry + association / regulator / standards / official data;
- industry + forum / community / newsletter / podcast / conference;
- industry + RSS / API / feed / alerts / changelog;
- industry + open source monitor / aggregator / awesome list on GitHub;
- known source name + alternatives / competitors / criticism.

Aim for at least 15 plausible candidates before narrowing, unless the niche is genuinely small. Cover all applicable roles in the taxonomy. Prefer original publishers, official repositories, and direct subscription pages over search-result pages or listicles.

If internet access is unavailable, do not invent current sources. Provide a provisional map, label it unverified, and give the exact search plan needed to validate it.

### 3. Verify every shortlisted source

Open the source itself and verify:

- ownership and whether it is primary, independent, community-run, or an aggregator;
- what it actually covers;
- evidence of recent activity or a published cadence;
- region and language;
- access model: free, registration, paywall, or paid;
- subscription/automation options: RSS, email, API, webhook, mobile app, or page monitoring;
- overlap with other candidates;
- obvious conflicts of interest or promotional bias.

Do not use GitHub stars, search rank, follower counts, or brand familiarity as proof of authority. They can indicate adoption, not correctness.

### 4. Run a reverse search

For leading candidates, search for inactivity, ownership changes, excessive promotion, duplicated reporting, disputed accuracy, feed/API restrictions, and better alternatives. Record decision-relevant limitations even when the source remains recommended.

### 5. Score and assemble the stack

Apply the rubric in `references/scoring-and-output.md`. Score personal usefulness separately from evidence authority. Use scores as an audit aid, not as a substitute for judgment.

Select a deliberately mixed starter stack:

- at least two discovery or practitioner-signal sources;
- at least two primary/official sources when they exist;
- at least one structured verification/data source;
- at least one interpretation source;
- at least one automation-friendly source if recurring monitoring is intended.

For medical, legal, financial, safety, or cybersecurity topics, require primary-source confirmation for decision-relevant claims. Clearly state that summaries are navigation rather than professional advice.

## Output contract

Lead with the answer. Produce:

1. **One-sentence verdict** describing the industry's information landscape.
2. **Recommended starter stack** of 5–8 sources for immediate use.
3. **Full source map** of 8–12 verified candidates, grouped by role.
4. **For each source:** name, direct URL, role, coverage, why it matters, update cadence, access, RSS/API/email availability, authority level, and limitation.
5. **Suggested monitoring recipe:** what belongs in a daily alert, weekly review, and monthly deep dive.
6. **Coverage gaps and confidence:** what was not verified or remains jurisdiction-dependent.

Cite every factual description with a direct link. Never link only to a search-results page.

When the user asks for an automation-ready result, additionally provide YAML using the schema in `references/scoring-and-output.md`. When the user asks to save the work, create `<industry>-source-map.md` and `<industry>-sources.yaml` in the requested workspace.

## Stop conditions

Stop researching when all required roles have adequate coverage, the shortlist has direct links and current-activity evidence, additional searches mostly repeat existing candidates, and material limitations have been checked. Prefer a small defensible list over a long directory.
