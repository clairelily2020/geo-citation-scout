# GEO Citation Scout

A Claude Code skill that reverse-engineers **GEO (Generative Engine Optimization)**: instead of guessing what AI search engines like to cite, it actually queries them with your product's real buyer questions, records what they cite back, and turns the findings into an executable content, community, and backlink strategy.

## The problem this solves

More buyers now ask Perplexity, ChatGPT, or Google's AI Overview a question before they ever visit a search engine results page or a company website. When someone asks *"best tool for X"* or *"Y alternatives"*, the AI engine picks a handful of sources and synthesizes an answer, and most companies have no idea whether they're one of those sources or not.

Guessing doesn't work here. This skill queries the engines directly with the same questions your buyers actually ask, records exactly what gets cited (which domain, what type of content, what structure, how fresh), and classifies each query as a win, a weak spot, or a total gap. Then it routes each result into a specific, non-generic action: reinforce what's already winning, rebuild what's losing to stale or generic content, or shift effort to community channels when the winning sources are forums like Reddit rather than any single company's website.

The output is not "you should publish more content." It's a per-question breakdown of who's winning, why, and what to do about it, plus, if asked, a concrete execution package: website/FAQ briefs, a platform-by-platform social content calendar with drafted posts, and a backlink/directory plan grounded in which third-party sites are already getting cited.

## How it works

1. **Analyze the product.** Given a URL (or a short description if the URL is too thin), extract positioning, ICP, known competitors, and pricing tier.
2. **Generate a query list.** 15–25 realistic buyer questions across types: informational/how-to, comparison, competitor-alternative, evaluative. Branded queries are excluded on purpose, buyers researching a category don't start by searching the vendor's name.
3. **Query the AI engines.** Perplexity (official API when available, or a manual query + markdown export fallback that turned out to be more reliable than browser automation in practice), ChatGPT (developer API or a logged-in browser session), and Google AI Overview (third-party SERP API or manual spot-checks, since there's no official API and it doesn't trigger reliably). Missing data is marked "not obtained," never guessed or filled in from another engine.
4. **Classify what's cited.** Domain, content type (competitor site, review aggregator, UGC/forum, blog, video, docs), structure (comparison table, Q&A, narrative, listicle), and freshness.
5. **Judge the gap.** Each query lands in one of: strong source (someone already owns this, don't force it), weak source (generic or stale, worth contesting), no citation at all (highest-priority open ground), or UGC-dominated (a signal to invest in community presence, not a landing page).
6. **Route to strategy and report.** Every judgment maps to a specific action, not a vague recommendation, plus a few structural checks: if a handful of queries all trace back to the same one page, that's a concentration risk worth flagging; if every win is self-published content, that's a trust-signal gap worth flagging too, since AI engines and skeptical buyers weight independent third-party sources higher than a brand talking about itself.
7. **(Optional) Build the execution package.** Turns the findings into website/FAQ content briefs, a social content calendar with platform-appropriate drafted copy, and a backlink plan built from directories/review sites already proven to get cited for this category. This step requires real input from the user first (actual customer feedback, actual product differentiation), it deliberately won't run on generic industry assumptions.

## What you get

- A per-query breakdown of who's cited, in what format, and how fresh
- A prioritized list of content gaps worth building, each backed by real citation data
- Flags for structural risks (single-page dependency, over-reliance on self-published sources)
- Optionally, a ready-to-execute content/social/backlink plan tied back to the specific findings that justify each recommendation

## Install

Copy this folder into `~/.claude/skills/`:

```bash
git clone https://github.com/<your-username>/geo-citation-scout.git ~/.claude/skills/geo-citation-scout
```

Claude Code picks up skills from that directory automatically.

## Requirements

- Optional: a `PERPLEXITY_API_KEY` environment variable for the fastest, most structured path (`scripts/query_perplexity.py`). Without it, the skill falls back to a manual query + export workflow that has proven more reliable than browser automation for running a full batch of queries.
- No other paid tooling is required to get useful results. Third-party AI-visibility trackers (Profound, Peec AI, Otterly.ai, etc.) and SERP APIs (SerpApi, DataForSEO) are optional upgrades for scaling up recurring monitoring, not a prerequisite.

## Structure

```
geo-citation-scout/
├── SKILL.md                          # entry point: the 6-step workflow
├── references/
│   ├── query-generation.md           # how to extract product info and build the query list
│   ├── engine-querying.md            # per-engine querying methods, reliability notes, fallbacks
│   ├── content-classification.md     # how to classify what gets cited
│   ├── strategy-routing.md           # judgment -> action mapping, plus structural risk checks
│   └── execution-package.md          # optional step: turning findings into a shippable plan
└── scripts/
    └── query_perplexity.py           # calls Perplexity's Sonar API, returns structured citations
```

## Boundaries

This is a read-only research tool. It doesn't post, comment, create accounts, or scrape at high frequency. Where it can't get data (an engine limitation, a missing API key), it says so explicitly rather than filling the gap with a guess or another engine's result.

## License

MIT
