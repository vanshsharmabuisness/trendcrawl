# 🔥 TrendCrawl
**[→ Live Demo](https://trendcrawl.netlify.app)**

**Multi-source trend intelligence, powered by Firecrawl.**

TrendCrawl scans several subreddits concurrently, extracts trending discussion titles, scores each one on a custom opportunity rubric (specificity, build-signal keyword density, cross-source overlap), and ranks the resulting demo ideas so the strongest ones surface first.

## What it does

- Scans an arbitrary list of subreddits **in parallel**, with a configurable concurrency pool (2/4/6 requests at a time)
- Retries failed fetches with exponential backoff instead of failing the whole run
- Extracts and deduplicates trending post titles per source
- Scores every title with a weighted heuristic (title specificity + build-signal keywords + repetition across sources) instead of picking ideas at random
- Optionally hands the top-ranked ideas to an LLM (any OpenAI-compatible key) to sharpen the copy — the ranking itself stays deterministic either way
- Renders a live run log and summary stats (sources scanned, signals found, average score, failed fetches)
- Exports the full ranked idea board as JSON for reuse elsewhere

## Run it

No install, no backend, no build step.

```
open index.html
```

## Stack

- Vanilla HTML / CSS / JS — no frameworks, no dependencies
- Firecrawl `/v1/scrape` REST API, called concurrently from the browser with a worker-pool pattern
- Optional: any OpenAI-compatible chat completions endpoint for idea refinement

## Design

Glassmorphic UI — blurred glass panels, ambient gradient blobs, thin typography.

## Privacy

Runs entirely client-side. Nothing is stored or sent anywhere except directly to Firecrawl (and optionally your LLM provider).
