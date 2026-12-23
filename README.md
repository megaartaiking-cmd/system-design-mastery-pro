# System Design Mastery — Pro

![Status](https://img.shields.io/badge/status-active-brightgreen) ![Focus](https://img.shields.io/badge/focus-system%20design-blue) ![License](https://img.shields.io/badge/license-MIT-green)

> Learn to design large-scale systems, with AI-era examples.

Premium AI agent skills: https://www.agensi.io/creators/ahmad-hasnain

System design is the art of trade-offs at scale: every choice buys something and costs something. This guide teaches the core concepts, the estimation math, and four worked designs — including an AI chatbot serving millions — so you can reason about architecture with confidence.

## Table of Contents

- [How to Use This Guide](#how-to-use-this-guide)
- [Core Concepts](#core-concepts)
- [Scaling](#scaling)
- [Load Balancing](#load-balancing)
- [Caching](#caching)
- [Databases](#databases)
- [Queues and Async Work](#queues-and-async-work)
- [CDN](#cdn)
- [Consistency](#consistency)
- [Rate Limiting](#rate-limiting)
- [Estimation Cheat Sheet](#estimation-cheat-sheet)
- [Worked Design: URL Shortener](#worked-design-url-shortener)
- [Worked Design: Chat App](#worked-design-chat-app)
- [Worked Design: Video Platform](#worked-design-video-platform)
- [Worked Design: AI Chatbot at Scale](#worked-design-ai-chatbot-at-scale)
- [Interview Framework](#interview-framework)
- [Contributing](#contributing)
- [License](#license)

## How to Use This Guide

1. Learn one concept and its trade-offs.
2. Apply it inside a worked design.
3. Redraw the design from memory a week later.
4. Practice explaining choices out loud.

## Core Concepts

| Concept | One-line idea |
|---|---|
| Latency | How long one request takes |
| Throughput | How many requests per second |
| Availability | Percentage of time the system works |
| Durability | Data survives failures |
| Idempotency | Retrying safely changes nothing twice |
| Backpressure | Slowing producers when consumers drown |

## Scaling

| Approach | How | Trade-off |
|---|---|---|
| Vertical | Bigger machine | Simple, but a hard ceiling |
| Horizontal | More machines | Complex, but grows far |
| Stateless services | Any server handles any request | Sessions move to shared stores |
| Sharding | Split data by key | Hot shards and rebalancing pain |

Rule of thumb: scale the bottleneck you measured, not the one you imagined.

## Load Balancing

- Distributes traffic across healthy servers
- Health checks remove dead instances automatically
- Algorithms: round-robin, least-connections, consistent hashing
- Layer 4 (transport) vs Layer 7 (HTTP-aware) balancing
- Sticky sessions only when truly needed — they fight statelessness

## Caching

| Layer | Example | Watch out for |
|---|---|---|
| Browser | Static assets | Stale versions |
| CDN | Images, video segments | Invalidation delays |
| Application | Computed results | Stampede on expiry |
| Database | Query results, hot rows | Inconsistent reads |

Cache patterns: cache-aside, write-through, write-behind. Every cache needs a TTL and an invalidation story.

## Databases

| Type | Strength | Weakness |
|---|---|---|
| Relational (SQL) | Joins, transactions, integrity | Horizontal scaling is work |
| Document | Flexible schema | Weak joins |
| Key-value | Blazing simple lookups | Only one access pattern |
| Wide-column | Massive write throughput | Query design is rigid |
| Graph | Relationship traversal | Niche operations |
| Vector | Similarity search for AI | Approximate results |

Scaling reads: replicas. Scaling writes: sharding. Scaling sanity: good indexes first.

## Queues and Async Work

Queues decouple producers from consumers.

- [ ] Emails, notifications, and reports belong in queues
- [ ] Consumers must be idempotent — messages repeat
- [ ] Dead-letter queues catch poison messages
- [ ] Monitor queue depth; it is your early-warning signal

| Pattern | Use |
|---|---|
| Work queue | Background jobs |
| Pub/sub | Fan-out events |
| Stream | Ordered, replayable events |

## CDN

A content delivery network caches content near users.

- Static assets, images, and video segments are ideal
- Push vs pull: pre-upload or fetch on first request
- Cache keys must include version or language where relevant
- Signed URLs protect paid or private content

## Consistency

| Model | Promise | Cost |
|---|---|---|
| Strong | Every read sees the latest write | Latency, availability |
| Eventual | Replicas converge over time | Stale reads possible |
| Read-your-writes | You see your own changes | Session tracking |

Choose per feature: bank balances strong, like counters eventual.

## Rate Limiting

Protects systems from abuse and accidents.

| Algorithm | Idea |
|---|---|
| Fixed window | Count per minute bucket |
| Sliding window | Smoother counting |
| Token bucket | Bursts allowed, average capped |
| Leaky bucket | Requests drain at fixed rate |

Return clear 429 responses with retry guidance. Limit by user, API key, and IP together.

## Estimation Cheat Sheet

| Quantity | Rough value |
|---|---|
| 1 million requests/day | ~12 requests/second average |
| Peak traffic | 2–5x average |
| 1 KB per request, 1M/day | ~1 GB/day |
| Seconds in a day | ~86,400 (≈10^5) |
| Memory access | ~100 ns |
| SSD read | ~100 µs |
| Same-region network round trip | ~1 ms |
| Cross-continent round trip | ~100+ ms |

Estimation method: users → actions per user → requests/second → bytes per request → storage per year. Round aggressively; orders of magnitude are the point.

## Worked Design: URL Shortener

Requirements: create short links, redirect fast, count clicks.

| Component | Design |
|---|---|
| Code generation | Counter encoded in base62, or random with collision check |
| Storage | Key-value or SQL table: code → long URL |
| Redirect path | Cache hot links; 301 vs 302 trade-off |
| Analytics | Async click events into a queue |
| Abuse | Rate limits, blocklist, expiry options |

Reads dwarf writes, so cache aggressively and keep redirects stateless.

## Worked Design: Chat App

Requirements: 1:1 and group messages, presence, history, delivery receipts.

| Component | Design |
|---|---|
| Transport | WebSockets with a connection gateway |
| Routing | Map user → connection server |
| Storage | Messages partitioned by conversation |
| Presence | Heartbeats with short TTL |
| Offline delivery | Queue plus push notifications |
| Ordering | Per-conversation sequence numbers |

## Worked Design: Video Platform

Requirements: upload, process, stream globally.

| Component | Design |
|---|---|
| Upload | Resumable, chunked, to object storage |
| Processing | Transcoding pipeline via job queue |
| Formats | Multiple resolutions, adaptive bitrate |
| Delivery | CDN with segment caching |
| Metadata | SQL for catalog, search index for discovery |
| Views | Async counters, batched writes |

## Worked Design: AI Chatbot at Scale

Requirements: streaming answers, conversation memory, tool use, cost control.

| Component | Design |
|---|---|
| Gateway | Auth, rate limits, request routing |
| Model layer | Pool of providers; small model for simple tasks |
| Streaming | Server-sent events, token by token |
| Memory | Recent messages plus summarized facts |
| Retrieval | Vector database over user documents |
| Tools | Sandboxed calls with approval gates |
| Caching | Semantic cache for repeated questions |
| Cost | Per-user budgets, token accounting |
| Safety | Input/output filtering, audit logs |
| Fallback | Queue or degrade gracefully on provider outage |

AI-specific lessons: latency is dominated by generation, costs scale with tokens, and evaluation pipelines matter as much as uptime.

## Interview Framework

| Minute | Step |
|---|---|
| 0–5 | Clarify requirements and scale |
| 5–10 | Estimate traffic and storage |
| 10–15 | Sketch API and data model |
| 15–35 | High-level design, then deep-dive bottlenecks |
| 35–45 | Trade-offs, failures, and improvements |

Checklist before you finish:

- [ ] Single points of failure identified
- [ ] Bottleneck named, with a mitigation
- [ ] Data consistency choice justified
- [ ] Monitoring and alerting mentioned
- [ ] Cost drivers acknowledged

## Contributing

Add worked designs, sharper trade-off tables, or estimation examples. Keep everything original, explain reasoning rather than name-dropping products, and include failure modes in every design.

## License

Released under the MIT License. Study, teach, and share with attribution.
