---
layout: post
title: "Cloudflare Search for Agents: Test the Endpoint Before You Expose It"
date: 2026-11-29 07:30:00 -0600
categories: [ai, engineering]
tags: [agents, cloudflare, infrastructure, mcp]
description: "Cloudflare can now turn a site into a discoverable Markdown search endpoint for agents. Here is what it returns, what it costs, and what to review before enabling it."
image: "/assets/images/posts/cloudflare-search-for-agents.png"
---

Cloudflare released Search for Agents, a switch that creates an AI Search index for a Cloudflare-managed site and exposes it at `/.well-known/search`. It also advertises that endpoint in page metadata so an agent can discover search instead of crawling pages one at a time.

The useful part is narrower than the name suggests: the endpoint retrieves source content as Markdown. It does not generate an answer. The calling agent keeps control of reasoning, citations, and the final response.

That separation can make documentation lookup faster and easier to inspect. It also creates a new public interface over indexed content, so enabling it deserves the same review as publishing an API.

<!--more-->

## What Changed

Search for Agents automates work that previously required creating and configuring a Cloudflare AI Search instance, connecting a website, and publishing a search interface.

After it is enabled for a zone, Cloudflare:

1. creates an AI Search instance;
2. crawls and indexes the site's content;
3. serves search results from the site's own domain;
4. adds metadata that tells agents where and how to search; and
5. supports GET requests plus the newer HTTP `QUERY` method.

An HTML page can advertise the interface with metadata like this:

```html
<meta name="agent:endpoint"
      content="https://example.com/.well-known/search?q={query}">
<meta name="agent:method" content="GET">
```

If Markdown for Agents is also enabled, the same discovery information can appear in YAML front matter returned to clients that request `text/markdown`.

This is useful agent plumbing, but the metadata is a Cloudflare convention rather than a new web standard. The `QUERY` method itself is standardized in RFC 10008; the `agent:*` discovery fields and `/.well-known/search` behavior described here are part of Cloudflare's product interface.

## A Small Test

Cloudflare enabled the feature on its developer documentation, so the behavior can be tested without creating an account or spending money:

```bash
curl --get 'https://developers.cloudflare.com/.well-known/search' \
  --data-urlencode 'q=What is the AI Search free plan daily crawl limit?'
```

The live response returned ranked Markdown excerpts from the limits and website-crawling documentation. The top result contained the relevant limit: Workers Free can crawl a maximum of 500 pages per day.

The response is retrieved material, not a synthesized answer. A client should still preserve source paths, decide whether the excerpt supports its conclusion, and avoid presenting the ranking score as factual confidence.

Cloudflare also accepts a request body with HTTP `QUERY`:

```bash
curl -X QUERY 'https://developers.cloudflare.com/.well-known/search' \
  --header 'Content-Type: application/json' \
  --data '{"q":"What are the included monthly query limits?"}'
```

RFC 10008 defines `QUERY` as safe and idempotent, with query input in the request body. That makes it a better semantic fit than POST for a read-only search and avoids putting long or sensitive query text in the URL. Client, proxy, WAF, cache, and observability support will take time to become universal, so keep GET available until the whole request path handles `QUERY` correctly.

No example repository is needed for this post. The public endpoint and two `curl` commands expose the important behavior without adding a wrapper project to maintain.

## Why We Are Paying Attention

Agents frequently waste context and network requests discovering which page contains an answer. A site-scoped retrieval endpoint changes that sequence:

```text
agent opens a page
        ↓
discovers the search endpoint
        ↓
sends one site-scoped query
        ↓
receives ranked Markdown excerpts
        ↓
reads the relevant source and answers
```

This can reduce broad crawling and gives the site owner one interface to observe, rate-limit, and improve. It also avoids stacking an opaque answer-generating model in front of an agent that already has a model. Retrieval remains retrieval.

The larger idea is portable even if a team does not use Cloudflare: publish an explicit, machine-readable search contract over content, return source-oriented results, and let the client own generation.

## Review The Index Before The Agent

The biggest operational risk is not the model. It is indexing the wrong content.

Before enabling the feature on a production zone:

- exclude admin, preview, staging, account, and internal documentation paths;
- verify that pages gated only by hard-to-guess URLs are not crawlable;
- inspect generated Markdown for hidden navigation text, stale fragments, and accidental secrets;
- confirm canonical URLs and duplicate-page handling;
- test deletion and recrawl behavior for removed content;
- apply bot controls, WAF rules, and rate limits to the search endpoint; and
- log queries without retaining sensitive text longer than necessary.

A public search API can make already-public information easier to enumerate. That is often the goal, but it changes the effort required to collect it. Security review should focus on authorization boundaries and content exposure, not merely whether the original page was reachable.

Prompt injection remains relevant too. Retrieved pages are untrusted input to the calling agent. Site owners should not place operational instructions in indexed content, and agent builders should treat returned Markdown as evidence, not authority.

## Cost And Operational Notes

Search for Agents is available on Workers Free and Paid plans, but its usage follows AI Search limits and pricing.

Cloudflare's current documentation says AI Search billing begins on **December 1, 2026**. Every account receives these monthly included amounts:

- 5 million ingestion tokens;
- 10 GB-month of storage;
- 1,000 semantic queries;
- 1,000 full-text queries; and
- up to 100 AI Search instances on Workers Free.

Beyond the included usage, the documented rates are $0.75 per million base-ingestion tokens, $2.00 per GB-month of storage, $0.75 per 1,000 semantic/vector/hybrid queries, and $0.10 per 1,000 full-text queries. Image processing adds $0.50 per million tokens.

Those figures make a small documentation site practical to test, but the toggle is not cost-free by definition. Recrawls, chunk overlap, OCR, storage, and public query volume all affect usage. Cloudflare counts ingestion after parsing and chunking, and repeated text in overlapping chunks is counted repeatedly.

For a controlled rollout:

1. enable it on a small public documentation zone;
2. narrow path filters before the first broad crawl;
3. record the initial page, token, and storage counts;
4. run a fixed set of representative and adversarial queries;
5. inspect source relevance and missing-content cases;
6. set billing notifications and endpoint protections; and
7. expand only after observing a full recrawl cycle.

Workers Free is capped at 500 crawled pages per day even though a discover crawl can address a much larger site. Large documentation sets may take time to become complete, so do not treat an early empty result as proof that content does not exist.

## What We Would Watch Next

The first question is whether agents reliably honor discovery metadata outside Cloudflare's own demonstrations. A discoverable endpoint only helps when clients use it, preserve citations, and fall back cleanly.

We would also watch adoption of RFC 10008 across clients and infrastructure. `QUERY` has useful semantics, but production support must include proxies, access logs, WAF rules, tracing, SDKs, and caches—not just `curl`.

Finally, measure retrieval quality against the site's own search. If the endpoint returns stale, duplicated, or weak excerpts, adding more agent integrations will amplify the problem. Search for Agents lowers the setup cost; it does not remove the work of governing content and evaluating retrieval.

## References

- [Cloudflare: Introducing Search for Agents](https://blog.cloudflare.com/search-for-agents/)
- [Cloudflare documentation: Search for Agents](https://developers.cloudflare.com/ai-search/how-to/search-for-agents/)
- [Cloudflare documentation: AI Search limits and pricing](https://developers.cloudflare.com/ai-search/platform/limits-pricing/)
- [Cloudflare documentation: website data sources](https://developers.cloudflare.com/ai-search/configuration/data-source/website/)
- [RFC 10008: The HTTP QUERY Method](https://www.rfc-editor.org/rfc/rfc10008.html)
