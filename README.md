# From Catalog to Chat: Building a Product RAG That Doesn't Hallucinate Prices

*A draft for the Airbyte Write for the Community program — Nitish Agarwal*

---

TL;DR: Most product RAG demos fail the moment they meet a real catalog. Not because of embedding models — because of data freshness, permissioning, and the gap between what the catalog says and what the site actually shows. This is the architecture I run in production at GoDaddy for 20M+ merchants: Airbyte for the boring, critical sync layer; a two-tier index that separates "facts" from "content"; and an evaluation harness that catches hallucinated prices before customers do.

---

## The demo that lied to you

Every RAG tutorial follows the same script: chunk a CSV, embed it, drop it in a vector store, ask "what's your return policy?" It works because return policies change twice a year.

Now ask it about a product price. Or stock. Or whether that plan includes a specific feature in the India storefront. Suddenly your chatbot is confidently quoting last month's price — and in commerce, a hallucinated price isn't a bug report, it's a pricing incident.

The problem isn't retrieval. It's that your index is stale, your sources disagree (catalog DB says one thing, CMS says another, the promotions engine says a third), and nobody defined which source wins.

## Treat your RAG pipeline as a data problem first

I lead the front-of-site engineering org at GoDaddy — four teams, 35+ engineers, responsible for what 20M+ customers see and, increasingly, the AI that generates it. When we built the RAG knowledge platform that grounds our AI content generation, the model work was maybe 20% of the effort. The other 80% was data engineering:

- **Ingestion.** Product catalogs, live site content, historical experiment learnings — from systems that neither like being polled nor agree on schemas.
- **Freshness.** A price embedded at 9 AM is wrong by noon during a sale.
- **Authority.** When catalog and CMS disagree, someone has to win — and it should be a configured rule, not model vibes.

This is where Airbyte earns its keep. We already ran streaming pipelines (Kinesis, Flink) for real-time personalization — that stack answers "what should this customer see right now" at 150ms p95. But RAG ingestion is a different workload: lots of batch-sync sources, periodic full refreshes for correctness, and change-data-capture from databases that belong to other teams. Running that on your streaming stack is like commuting on a race bike. Possible, painful, unnecessary.

## The architecture that survived production

**Two indexes, not one.** This is the single biggest thing I'd tell my past self.

Index one: **facts** — SKUs, prices, stock, feature matrices, plan limits. Small documents, strict schema, synced frequently, retrieved with exact-match-first (filters, not just vectors). These get quoted verbatim to customers, so they're versioned and timestamped.

Index two: **content** — marketing copy, help articles, category descriptions, experiment learnings. Chunked, embedded, retrieved semantically. These inform tone and context; they never authoritatively state a price.

When the model answers "how much is X", the fact index supplies the number, the content index supplies the framing. Hallucinated prices drop to near-zero because the model isn't *generating* prices at all — it's quoting.

**Airbyte sits at the base of both.** Catalog DB and CRM flow in via CDC, CMS via API connector, analytics warehouse via batch sync. Each source lands in a staging layer with a `synced_at` watermark — which brings us to the part every tutorial skips.

## Freshness is a contract, not a slider

Define, per source, a maximum acceptable staleness — then make violations visible. Our rule of thumb:

- Prices/stock: 15 minutes
- Product metadata: 1 hour
- Help content: 24 hours

Every retrieved fact carries its `synced_at`. The prompt layer refuses to answer price questions from documents older than the freshness contract — it falls back to a live lookup or says "check the product page." A chatbot that admits uncertainty keeps more customers than one that's confidently wrong.

Airbyte's sync schedules and incremental modes do the heavy lifting here; you're mostly deciding frequencies and alerting on sync failures (a failed sync is a future hallucination — page on it).

## Conflicts: make the catalog win, on purpose

When sources disagree, we resolve in a defined order: catalog DB (pricing/SKU authority) → CMS (content authority) → promotions engine (overrides with expiry timestamps, never permanent truth). The LLM never adjudicates. It receives already-reconciled context.

That sounds obvious. We learned it the hard way: early on, we fed both catalog and CMS into one index and let retrieval sort it out. During a sale, the model would quote whichever version chunked more nicely. Embedding similarity has no idea which system owns the truth.

## Evaluate like an engineer, not a vibes-checker

Before any of this touches customers, it passes an eval harness:

- **Groundedness:** every price/feature claim in a response must trace to a retrieved fact document (we use structured output + rule checks, not just an LLM grader).
- **Freshness:** synthetic "stale price" tests — inject yesterday's price, assert the system refuses or corrects.
- **Conflict drills:** disagreeing sources in, single reconciled answer out.

This is the same discipline as CI for code. You wouldn't ship an untested commit; don't ship untested retrieval.

## What I'd build with, starting today

If I started a fresh product-RAG project on a startup budget: Airbyte (OSS or Cloud) syncing catalog + CMS into Postgres with **pgvector** for the fact index, a separate embedded corpus for content, and Metabase on the staging layer so product managers can *see* staleness per source. Keep the streaming stack out of it until you genuinely need sub-second ingestion — you probably don't.

The uncomfortable summary: your RAG system is a data platform with a language model bolted on the read side. Spend your architecture budget on the 80% — ingestion, freshness, authority, evaluation — and the model part mostly works. We spent months learning that so you can spend an afternoon.

---

*Nitish Agarwal is a Senior Engineering Manager at GoDaddy, where he leads the front-of-site organization and its AI platform strategy. He's spoken at EuroPython, EuroSciPy, and PyCon AU on building production MCP servers, and writes about agentic systems on Medium.*
