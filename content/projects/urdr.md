---
title: "urdr"
slug: "urdr"
description: "An MCP server and CLI that correlates logs by business key across services and pseudonymizes them for LLM analysis"
date: "2026-12-16T12:00:00Z"
tags: ["rust", "mcp", "llm", "logs", "privacy"]
status: "active"
github_url: "https://github.com/alnovis/urdr"
featured: true
cover_image: "urdr-project-cover.svg"
---

<style>
.urd-fig{margin:2rem 0}
.urd-fig svg{display:block;width:100%;height:auto}
.urd-cap{color:var(--color-text-muted);font-size:.9rem;text-align:center;margin-top:.5rem}
.urd-txt{fill:var(--color-text);font:13px var(--font-sans)}
.urd-ttl{fill:var(--color-text);font:600 13px var(--font-sans)}
.urd-lbl{fill:var(--color-text-muted);font:13px var(--font-sans)}
.urd-acc{fill:var(--color-accent);font:600 13px var(--font-sans)}
.urd-mono{fill:var(--color-text);font:12px var(--font-mono);white-space:pre;font-variant-ligatures:none}
.urd-monom{fill:var(--color-text-muted);font:12px var(--font-mono);white-space:pre;font-variant-ligatures:none}
.urd-t-acc{fill:var(--color-accent)}
.urd-t-bad{fill:#f87171}
.urd-t-blue{fill:#6ca1e5}
.urd-bad{fill:#f87171;font:600 13px var(--font-sans)}
.urd-warn{fill:var(--color-warning);font:600 13px var(--font-sans)}
.urd-big{fill:var(--color-text);font:500 17px var(--font-sans)}
.urd-sec{fill:var(--color-text-muted);font:13px var(--font-sans);letter-spacing:.1em}
.urd-small{fill:var(--color-text-muted);font:12px var(--font-sans)}
.urd-boxm{fill:#111d1b;stroke:var(--color-accent);stroke-width:2}
.urd-tag{fill:var(--color-bg-secondary);stroke:var(--color-border);stroke-width:1}
.urd-grp{fill:none;stroke:#373b3b;stroke-width:1.5;stroke-dasharray:6 4}
.urd-axis{fill:none;stroke:var(--color-border);stroke-width:1}
.urd-line{fill:none;stroke:var(--color-text-muted);stroke-width:1.5}
.urd-linea{fill:none;stroke:var(--color-accent);stroke-width:2}
.urd-linew{fill:none;stroke:var(--color-warning);stroke-width:2}
.urd-x{fill:none;stroke:#ef4444;stroke-width:2}
.urd-dota{fill:var(--color-accent)}
.urd-dotm{fill:var(--color-text-muted)}
.urd-ring{fill:none;stroke:var(--color-accent);stroke-width:2}
.urd-bg{fill:var(--color-bg)}
.urd-box{fill:var(--color-bg-secondary);stroke:var(--color-border);stroke-width:1.5}
.urd-boxa{fill:var(--color-bg-secondary);stroke:var(--color-accent);stroke-width:1.5}
.urd-boxb{fill:var(--color-bg-secondary);stroke:#ef4444;stroke-width:1.5}
.urd-arr{fill:none;stroke:var(--color-text-muted);stroke-width:1.5;marker-end:url(#urd-arrow)}
.urd-arra{fill:none;stroke:var(--color-accent);stroke-width:1.5;marker-end:url(#urd-arrow-a)}
.urd-arrb{fill:none;stroke:#ef4444;stroke-width:1.5;marker-end:url(#urd-arrow-b)}
.urd-arra2{fill:none;stroke:var(--color-accent);stroke-width:1.5;marker-start:url(#urd-arrow-a);marker-end:url(#urd-arrow-a)}
.urd-arrhead{fill:var(--color-text-muted)}
.urd-arrhead-a{fill:var(--color-accent)}
.urd-arrhead-b{fill:#ef4444}
</style>

<svg width="0" height="0" style="position:absolute" aria-hidden="true">
<defs>
<marker id="urd-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path class="urd-arrhead" d="M0,0 L10,5 L0,10 z"/></marker>
<marker id="urd-arrow-a" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path class="urd-arrhead-a" d="M0,0 L10,5 L0,10 z"/></marker>
<marker id="urd-arrow-b" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path class="urd-arrhead-b" d="M0,0 L10,5 L0,10 z"/></marker>
</defs></svg>

urdr prepares logs for analysis by an LLM. Given a business key -- an order ID, a payment ID, a user ID -- it collects the messages that reference it across services, reconstructs the key's timeline, runs checks and returns one compact report. Detected personal data and secrets in the report are replaced with stable pseudonymous tokens. A single binary, `urd`, serves as an MCP server for coding agents and as a CLI.

## Why

<figure class="urd-fig">
<svg viewBox="0 0 800 300" role="img" aria-label="Two ways one order reaches the model provider. Raw log access sends the lines as stored, with the card number, the bearer token, the buyer's name, email and phone as they are. urdr sends one report: the checks that failed for the order, and the buyer as tokens that appear in all three parcels.">
<text class="urd-ttl" x="0" y="60">raw log access</text>
<text class="urd-lbl" x="0" y="80">lines as stored</text>
<rect class="urd-box" x="120" y="10" width="510" height="104" rx="6"/>
<text class="urd-mono" x="136" y="38">payment-gateway  card=<tspan class="urd-t-bad">4242424242424242</tspan></text>
<text class="urd-mono" x="136" y="58">payment-gateway  Authorization: Bearer <tspan class="urd-t-bad">eyJhbGciOiJIUzI1NiIs...</tspan></text>
<text class="urd-mono" x="136" y="78">warehouse-worker label for customerName=<tspan class="urd-t-bad">Jane Doe</tspan></text>
<text class="urd-mono" x="136" y="98">courier-sync     recipient <tspan class="urd-t-bad">jane.doe@example.com +44 20 7946 0958</tspan></text>
<path class="urd-arrb" d="M630,62 L666,62"/>
<rect class="urd-boxb" x="670" y="34" width="130" height="56" rx="6"/>
<text class="urd-txt" x="735" y="58" text-anchor="middle">model provider</text>
<text class="urd-bad" x="735" y="78" text-anchor="middle">gets the values</text>
<text class="urd-ttl" x="0" y="212">urdr</text>
<text class="urd-lbl" x="0" y="232">one report per key</text>
<rect class="urd-boxa" x="120" y="146" width="510" height="146" rx="6"/>
<text class="urd-monom" x="136" y="172">## Checks</text>
<text class="urd-mono" x="136" y="192">Latency: r3 warehouse-worker -> courier-sync +51.1 s (max 30.0 s)</text>
<text class="urd-mono" x="136" y="212">Rejected: r3 m13 courier rejected: "address not serviceable"</text>
<text class="urd-monom" x="136" y="240">## Row links</text>
<text class="urd-mono" x="136" y="260"><tspan class="urd-t-acc">&lt;email:66026bc7bc8b&gt;</tspan> appears in r1, r2, r3</text>
<text class="urd-mono" x="136" y="280"><tspan class="urd-t-acc">&lt;person:2a98f5538647&gt;</tspan> appears in r1, r2, r3</text>
<path class="urd-arra" d="M630,219 L666,219"/>
<rect class="urd-boxa" x="670" y="191" width="130" height="56" rx="6"/>
<text class="urd-txt" x="735" y="215" text-anchor="middle">model provider</text>
<text class="urd-acc" x="735" y="235" text-anchor="middle">gets tokens</text>
</svg>
<figcaption class="urd-cap">The same order, two ways to the model.</figcaption>
</figure>

Investigating a production incident with an AI agent runs into two problems:

- **Logs carry personal data and secrets.** Email addresses, phone numbers, card numbers, names and auth tokens in headers would go to the model provider with everything else.
- **The question spans services.** "What happened to this order" is answered by messages from four or five services, sometimes in different backends. Trace IDs do not always help: they are lost across queues, batch jobs and older services, and a business key outlives any single trace.

Compared with two common approaches:

| | Raw log access | Placeholder masking | urdr |
|---|---|---|---|
| What the model gets | the lines a query returns | the same text, detected values replaced by a placeholder per category | the timeline of one key across services and backends |
| Personal data and secrets | as stored in the logs | replaced where a detector finds them | replaced in urd where detected, in text, fields and encoded bodies |
| The same buyer in two messages | visible, with the value | lost: every email is `<email>` | kept: one token per value in the session |
| Fields and JSON | as the backend returns them | as the detectors find values in them | only allowed fields pass; the rest is hidden and counted |
| Size | as many lines as the query returns | as many lines as the query returns | one size-capped report; truncation is announced with a continuation call |

## How It Works

<figure class="urd-fig">
<svg viewBox="0 0 800 250" role="img" aria-label="Claude Code and other MCP clients talk to urd over MCP on stdio, and a person uses the urd command line. urd holds the profiles, the checks and the sanitizer, never calls a model, and fetches a key's messages from the log backends when timeline is called: Graylog, Loki, Grafana, OpenSearch, ClickHouse and log files.">
<rect class="urd-box" x="0" y="24" width="170" height="52" rx="6"/>
<text class="urd-txt" x="85" y="46" text-anchor="middle">Claude Code</text>
<text class="urd-lbl" x="85" y="64" text-anchor="middle">MCP, stdio</text>
<rect class="urd-box" x="0" y="104" width="170" height="52" rx="6"/>
<text class="urd-txt" x="85" y="126" text-anchor="middle">other MCP clients</text>
<text class="urd-lbl" x="85" y="144" text-anchor="middle">MCP, stdio</text>
<rect class="urd-box" x="0" y="184" width="170" height="52" rx="6"/>
<text class="urd-txt" x="85" y="206" text-anchor="middle">a person</text>
<text class="urd-lbl" x="85" y="224" text-anchor="middle">urd CLI</text>
<path class="urd-line" d="M170,50 L198,50 Q220,50 220,72 L220,130"/>
<path class="urd-line" d="M170,130 L220,130"/>
<path class="urd-line" d="M170,210 L198,210 Q220,210 220,188 L220,130"/>
<path class="urd-arr" d="M220,130 L286,130"/>
<rect class="urd-boxm" x="290" y="86" width="200" height="88" rx="8"/>
<text class="urd-big" x="390" y="124" text-anchor="middle">urd</text>
<text class="urd-lbl" x="390" y="146" text-anchor="middle">profiles, checks, sanitizer</text>
<text class="urd-lbl" x="390" y="198" text-anchor="middle">never calls a model</text>
<path class="urd-arr" d="M490,130 L606,130"/>
<text class="urd-lbl" x="548" y="120" text-anchor="middle">fetch on timeline</text>
<rect class="urd-grp" x="610" y="4" width="190" height="240" rx="8"/>
<text class="urd-sec" x="705" y="28" text-anchor="middle">LOG BACKENDS</text>
<rect class="urd-tag" x="630" y="40" width="150" height="28" rx="4"/>
<text class="urd-txt" x="705" y="59" text-anchor="middle">Graylog</text>
<rect class="urd-tag" x="630" y="72" width="150" height="28" rx="4"/>
<text class="urd-txt" x="705" y="91" text-anchor="middle">Loki</text>
<rect class="urd-tag" x="630" y="104" width="150" height="28" rx="4"/>
<text class="urd-txt" x="705" y="123" text-anchor="middle">Grafana</text>
<rect class="urd-tag" x="630" y="136" width="150" height="28" rx="4"/>
<text class="urd-txt" x="705" y="155" text-anchor="middle">OpenSearch</text>
<rect class="urd-tag" x="630" y="168" width="150" height="28" rx="4"/>
<text class="urd-txt" x="705" y="187" text-anchor="middle">ClickHouse</text>
<rect class="urd-tag" x="630" y="200" width="150" height="28" rx="4"/>
<text class="urd-txt" x="705" y="219" text-anchor="middle">log files</text>
</svg>
<figcaption class="urd-cap">Agents and people reach the logs through one binary.</figcaption>
</figure>

A source describes a log backend; a profile describes a pipeline: how the key appears in each service's messages, how services map to pipeline stages, what to check and which fields may be shown. The agent calls `timeline` with a profile, a source and a key. urd fetches the key's messages (and, when the profile asks for it, a second batch linked by a trace ID) and returns the report with a handle. `messages` and `message` read the messages behind that handle from the session cache, without fetching again.

Correlation, checks and sanitization are deterministic and run in urd before anything reaches the agent; urdr never calls a model. The choice of model, including locally hosted models, is left to the client.

## The Path of One Key

<figure class="urd-fig">
<svg viewBox="0 0 800 244" role="img" aria-label="The three parcels of order 50317 on one time axis from 14:02:10 to 14:03:00. Parcel 1 is created, packed three seconds later and handed to the courier five seconds after that. Parcel 2 is packed, the packing message arrives again and is rejected as already packed, and the courier gets it 43 seconds after packing, over the 30 second limit. Parcel 3 is packed 140 milliseconds before checkout logged it as created, marked as possible clock skew, and the courier rejects it 51.1 seconds after packing because the address is not serviceable.">
<path class="urd-axis" d="M140,60 L780,60"/>
<path class="urd-axis" d="M140,120 L780,120"/>
<path class="urd-axis" d="M140,180 L780,180"/>
<text class="urd-ttl" x="0" y="65">r1</text>
<text class="urd-lbl" x="28" y="65">parcel 1</text>
<text class="urd-ttl" x="0" y="125">r2</text>
<text class="urd-lbl" x="28" y="125">parcel 2</text>
<text class="urd-ttl" x="0" y="185">r3</text>
<text class="urd-lbl" x="28" y="185">parcel 3</text>
<path class="urd-line" d="M171.5,60 L203,60"/>
<path class="urd-linea" d="M203,60 L255.5,60"/>
<circle class="urd-dotm" cx="171.5" cy="60" r="4.5"/>
<circle class="urd-dota" cx="203" cy="60" r="4.5"/>
<circle class="urd-dota" cx="255.5" cy="60" r="4.5"/>
<text class="urd-lbl" x="171.5" y="82" text-anchor="middle">created</text>
<text class="urd-lbl" x="207" y="46" text-anchor="end">packed</text>
<text class="urd-lbl" x="251" y="46">handed to courier</text>
<path class="urd-line" d="M171.7,120 L213.5,120"/>
<path class="urd-linew" d="M213.5,120 L665,120"/>
<circle class="urd-dotm" cx="171.7" cy="120" r="4.5"/>
<circle class="urd-dota" cx="213.5" cy="120" r="4.5"/>
<path class="urd-x" d="M215,115 L223,125 M223,115 L215,125"/>
<circle class="urd-dota" cx="665" cy="120" r="4.5"/>
<text class="urd-bad" x="214" y="104">already packed, redelivered</text>
<text class="urd-lbl" x="665" y="104" text-anchor="middle">handed to courier</text>
<text class="urd-warn" x="440" y="140" text-anchor="middle">+43.0 s, over the 30 s limit</text>
<path class="urd-linew" d="M170.5,180 L707,180"/>
<circle class="urd-dotm" cx="171.9" cy="180" r="3"/>
<circle class="urd-ring" cx="170.5" cy="180" r="7"/>
<path class="urd-x" d="M703,175 L711,185 M711,175 L703,185"/>
<text class="urd-txt" x="150" y="164">packed 140 ms before created: skew?</text>
<text class="urd-bad" x="713" y="164" text-anchor="end">rejected: address not serviceable</text>
<text class="urd-warn" x="440" y="200" text-anchor="middle">+51.1 s, over the 30 s limit</text>
<path class="urd-axis" d="M140,214 L780,214"/>
<path class="urd-axis" d="M161,214 L161,219 M266,214 L266,219 M371,214 L371,219 M476,214 L476,219 M581,214 L581,219 M686,214 L686,219"/>
<text class="urd-small" x="161" y="234" text-anchor="middle">14:02:10</text>
<text class="urd-small" x="266" y="234" text-anchor="middle">14:02:20</text>
<text class="urd-small" x="371" y="234" text-anchor="middle">14:02:30</text>
<text class="urd-small" x="476" y="234" text-anchor="middle">14:02:40</text>
<text class="urd-small" x="581" y="234" text-anchor="middle">14:02:50</text>
<text class="urd-small" x="686" y="234" text-anchor="middle">14:03:00</text>
</svg>
<figcaption class="urd-cap">The trace of the example order, drawn to scale.</figcaption>
</figure>

The report starts with what went wrong, then shows the trace behind it: one row per related entity (a parcel, a payment attempt, a receipt) and its delay at every stage. urdr finds:

- delays between stages over a limit;
- rejections and errors, with the originating message;
- duplicate events, including message redelivery;
- gaps in numbering and missing pipeline stages;
- events logged before the row they belong to, shown as a negative delay and marked `skew?`: possible clock skew between hosts, never clamped to zero.

Events matching multiple rows are marked as `(ambiguous)`. Unmatched events are listed separately rather than discarded.

## Correlation-Preserving Pseudonymization

<figure class="urd-fig">
<svg viewBox="0 0 800 190" role="img" aria-label="Three messages of order 50317 carry one buyer's email, once written with capital letters; a message of order 50318 carries another buyer's email. Masking turns all four into the same placeholder, so neither the link nor the difference survives. urdr gives the first buyer one token in all three messages and the second buyer a different token.">
<text class="urd-lbl" x="192" y="20" text-anchor="middle">m11, parcel 1</text>
<text class="urd-lbl" x="362" y="20" text-anchor="middle">m12, parcel 2</text>
<text class="urd-lbl" x="532" y="20" text-anchor="middle">m13, parcel 3</text>
<text class="urd-lbl" x="702" y="20" text-anchor="middle">order 50318, m3</text>
<text class="urd-ttl" x="0" y="56">in the logs</text>
<rect class="urd-box" x="110" y="34" width="164" height="34" rx="6"/>
<text class="urd-mono" x="192" y="56" text-anchor="middle">jane.doe@example.com</text>
<rect class="urd-box" x="280" y="34" width="164" height="34" rx="6"/>
<text class="urd-mono" x="362" y="56" text-anchor="middle">jane.doe@example.com</text>
<rect class="urd-box" x="450" y="34" width="164" height="34" rx="6"/>
<text class="urd-mono" x="532" y="56" text-anchor="middle">Jane.Doe@Example.com</text>
<rect class="urd-box" x="620" y="34" width="164" height="34" rx="6"/>
<text class="urd-mono" x="702" y="56" text-anchor="middle">john.roe@example.com</text>
<text class="urd-ttl" x="0" y="102">masking</text>
<text class="urd-bad" x="0" y="120">links lost</text>
<rect class="urd-box" x="110" y="88" width="164" height="34" rx="6"/>
<text class="urd-monom" x="192" y="110" text-anchor="middle">&lt;email&gt;</text>
<rect class="urd-box" x="280" y="88" width="164" height="34" rx="6"/>
<text class="urd-monom" x="362" y="110" text-anchor="middle">&lt;email&gt;</text>
<rect class="urd-box" x="450" y="88" width="164" height="34" rx="6"/>
<text class="urd-monom" x="532" y="110" text-anchor="middle">&lt;email&gt;</text>
<rect class="urd-box" x="620" y="88" width="164" height="34" rx="6"/>
<text class="urd-monom" x="702" y="110" text-anchor="middle">&lt;email&gt;</text>
<text class="urd-ttl" x="0" y="156">urdr</text>
<text class="urd-acc" x="0" y="174">links kept</text>
<rect class="urd-boxa" x="110" y="142" width="164" height="34" rx="6"/>
<text class="urd-mono" x="192" y="164" text-anchor="middle"><tspan class="urd-t-acc">&lt;email:66026bc7bc8b&gt;</tspan></text>
<rect class="urd-boxa" x="280" y="142" width="164" height="34" rx="6"/>
<text class="urd-mono" x="362" y="164" text-anchor="middle"><tspan class="urd-t-acc">&lt;email:66026bc7bc8b&gt;</tspan></text>
<rect class="urd-boxa" x="450" y="142" width="164" height="34" rx="6"/>
<text class="urd-mono" x="532" y="164" text-anchor="middle"><tspan class="urd-t-acc">&lt;email:66026bc7bc8b&gt;</tspan></text>
<rect class="urd-box" x="620" y="142" width="164" height="34" rx="6"/>
<text class="urd-mono" x="702" y="164" text-anchor="middle"><tspan class="urd-t-blue">&lt;email:a31196ba0130&gt;</tspan></text>
</svg>
<figcaption class="urd-cap">One buyer keeps one token across messages; another buyer gets a different one.</figcaption>
</figure>

Masking every email as `<email>` hides whether two messages refer to the same buyer. urdr replaces each value with a keyed token instead: within a session, equal values get equal tokens, such as `<email:66026bc7bc8b>`, regardless of the service that logged them (email addresses are compared case-insensitively), and different values get different tokens. The report lists tokens shared by several rows. A profile keyed by email accepts such a token as its key, and links between profiles are offered as follow-up calls with tokens, so the model can follow the buyer without seeing the address.

A session is one server process. Tokens are stable within a process but not across processes. Conversations served by the same process share them. `urd reveal` recovers a value only by refetching the messages with the master secret.

## Deny by Default

<figure class="urd-fig">
<svg viewBox="0 0 800 232" role="img" aria-label="The first message of the example order carries JSON with the order ID, the items and a customer object with name, email, phone and address. The profile allows the order ID and the items, so they reach the model. The customer object is not allowed: it is dropped and counted, and the model sees hidden 1 in its place.">
<rect class="urd-box" x="0" y="10" width="360" height="214" rx="6"/>
<text class="urd-ttl" x="16" y="34">m1, checkout-api, JSON in the text</text>
<rect class="urd-grp" x="8" y="48" width="344" height="68" rx="8"/>
<text class="urd-mono" x="18" y="68"><tspan class="urd-t-acc">order.id</tspan></text>
<text class="urd-mono" x="144" y="68">"50317"</text>
<text class="urd-mono" x="18" y="88"><tspan class="urd-t-acc">items[].sku</tspan></text>
<text class="urd-mono" x="144" y="88">"KB-104", "MS-220", "CB-031"</text>
<text class="urd-mono" x="18" y="108"><tspan class="urd-t-acc">items[].qty</tspan></text>
<text class="urd-mono" x="144" y="108">1, 2, 1</text>
<rect class="urd-grp" x="8" y="128" width="344" height="88" rx="8"/>
<text class="urd-monom" x="18" y="148">customer.name</text>
<text class="urd-mono" x="144" y="148">"Jane Doe"</text>
<text class="urd-monom" x="18" y="168">customer.email</text>
<text class="urd-mono" x="144" y="168">"jane.doe@example.com"</text>
<text class="urd-monom" x="18" y="188">customer.phone</text>
<text class="urd-mono" x="144" y="188">"+44 20 7946 0958"</text>
<text class="urd-monom" x="18" y="208">customer.address</text>
<text class="urd-mono" x="144" y="208">"221B Baker Street, London"</text>
<path class="urd-arra" d="M352,82 C411,82 407,110 466,110"/>
<text class="urd-acc" x="372" y="74">allowed</text>
<path class="urd-arr" d="M352,172 C411,172 407,178 466,178"/>
<text class="urd-lbl" x="368" y="196">not allowed:</text>
<text class="urd-lbl" x="368" y="214">hidden, counted</text>
<rect class="urd-boxa" x="470" y="40" width="330" height="152" rx="6"/>
<text class="urd-ttl" x="486" y="64">what the model gets</text>
<text class="urd-mono" x="486" y="90">Order 50317 placed</text>
<text class="urd-mono" x="486" y="110">{items: [{qty: 1, sku: KB-104},</text>
<text class="urd-mono" x="486" y="128">         {qty: 2, sku: MS-220},</text>
<text class="urd-mono" x="486" y="146">         {qty: 1, sku: CB-031}],</text>
<text class="urd-mono" x="486" y="164"> order: {id: 50317},</text>
<text class="urd-mono" x="486" y="182"> hidden 1}</text>
</svg>
<figcaption class="urd-cap">Fields pass only through the profile's allow list; the rest is counted.</figcaption>
</figure>

Fields of a message and keys of JSON inside it reach the model only if the profile allows them. Everything else is hidden, and the report shows how many values were hidden.

Encoded values are decoded before detection, up to three nested layers: JSON inside text, base64, URL encoding, JWT, escaped bytes. A base64-encoded secret inside a JSON string inside a log line therefore reaches the detectors; decoding exposes nested values but does not guarantee that every secret is recognized. Detectors cover emails, phone numbers, payment card numbers, IBANs, credentials (JWTs, bearer and basic tokens, connection strings, secrets after key names), values after personal key names and long opaque strings such as API keys and trace IDs. For stricter disclosure control a profile can send no message text at all, only what its rules say about each message.

## Profiles and Backends

A profile is a TOML file, not code. The format has been checked on two unrelated pipelines and has been frozen since 0.4.0: it changes only by additions that keep existing profiles working.

Backends are declared the same way. Presets ship for Graylog, Loki, Grafana (over Loki), OpenSearch and ClickHouse, each tested against the real engine; log files work as well, as JSONL or as lines parsed by a regex. A backend with a JSON API over HTTP is added as a source file, not code, as long as its authentication, paging and query language are among the built-in ones: the file holds the request and a jq expression that maps the response to messages. The backend query is only a coarse prefilter and exact matching runs in urd, so a profile does not depend on the backend's query language.

## Trust Boundary

<figure class="urd-fig">
<svg viewBox="0 0 800 270" role="img" aria-label="Log backends run on remote hosts. On this machine: urd, the key store with the source credentials and the master secret, the audit log, the MCP client with its agent, and a person who can run urd reveal at a terminal. urd fetches raw messages from the backends and exchanges reports and token keys with the MCP client over MCP; the client sends the reports, with detected values as tokens, to the model provider. The model has no tool to reveal a value.">
<rect class="urd-grp" x="0" y="2" width="130" height="264" rx="8"/>
<text class="urd-sec" x="65" y="26" text-anchor="middle">BACKENDS</text>
<rect class="urd-box" x="10" y="118" width="110" height="70" rx="6"/>
<text class="urd-txt" x="65" y="148" text-anchor="middle">logs</text>
<text class="urd-lbl" x="65" y="168" text-anchor="middle">remote hosts</text>
<rect class="urd-grp" x="146" y="2" width="438" height="264" rx="8"/>
<text class="urd-sec" x="162" y="26">THIS MACHINE</text>
<rect class="urd-box" x="166" y="40" width="150" height="50" rx="6"/>
<text class="urd-txt" x="241" y="61" text-anchor="middle">audit log</text>
<text class="urd-lbl" x="241" y="79" text-anchor="middle">no original values</text>
<rect class="urd-boxm" x="166" y="118" width="150" height="70" rx="8"/>
<text class="urd-big" x="241" y="150" text-anchor="middle">urd</text>
<text class="urd-lbl" x="241" y="172" text-anchor="middle">checks, sanitizer</text>
<rect class="urd-box" x="166" y="210" width="124" height="50" rx="6"/>
<text class="urd-txt" x="228" y="231" text-anchor="middle">key store</text>
<text class="urd-lbl" x="228" y="249" text-anchor="middle">secrets</text>
<rect class="urd-box" x="436" y="118" width="134" height="70" rx="6"/>
<text class="urd-txt" x="503" y="146" text-anchor="middle">MCP client</text>
<text class="urd-lbl" x="503" y="168" text-anchor="middle">agent with a shell</text>
<rect class="urd-box" x="436" y="210" width="134" height="50" rx="6"/>
<text class="urd-txt" x="503" y="231" text-anchor="middle">a person</text>
<text class="urd-lbl" x="503" y="249" text-anchor="middle">urd reveal</text>
<path class="urd-arr" d="M120,153 L162,153"/>
<path class="urd-arr" d="M228,210 L228,192"/>
<path class="urd-arr" d="M241,118 L241,94"/>
<path class="urd-arr" d="M436,235 L317,235 Q303,235 303,221 L303,192"/>
<path class="urd-arra2" d="M320,153 L432,153"/>
<text class="urd-acc" x="376" y="143" text-anchor="middle">MCP</text>
<text class="urd-lbl" x="376" y="172" text-anchor="middle">reports, tokens</text>
<rect class="urd-grp" x="600" y="2" width="200" height="264" rx="8"/>
<text class="urd-sec" x="616" y="26">MODEL PROVIDER</text>
<rect class="urd-box" x="650" y="118" width="140" height="70" rx="6"/>
<text class="urd-txt" x="720" y="146" text-anchor="middle">the model</text>
<text class="urd-lbl" x="720" y="168" text-anchor="middle">no reveal tool</text>
<path class="urd-arra" d="M570,153 L646,153"/>
<rect class="urd-bg" x="580" y="129" width="56" height="18"/>
<text class="urd-acc" x="608" y="143" text-anchor="middle">reports</text>
<rect class="urd-bg" x="572" y="159" width="74" height="18"/>
<text class="urd-lbl" x="609" y="172" text-anchor="middle">with tokens</text>
</svg>
<figcaption class="urd-cap">Detected values leave the machine only as tokens.</figcaption>
</figure>

- A token turns back into its value only with `urd reveal`, run by a person at a terminal after a confirmation. It refetches the messages, so it works only while the backend retains them; tokens of credential categories (payment card numbers, IBANs, JWTs, bearer tokens, connection strings) also require `--credential`. No MCP tool reveals values.
- A key that is itself personal, such as a phone number, is requested from the person through MCP elicitation, never taken from the model. If the client does not support form elicitation or declines the request, the call fails and points to `urd timeline` in a terminal, which reads the key with echo off.
- Tool calls, fetches and reveals go to a local audit log, which never holds original values.
- Log text is fenced as data, and the server tells the model never to follow instructions inside it. This reduces the risk of prompt injection through logs but does not remove it.

urdr controls what its own tools return. An agent with a shell under the same OS user can still read the logs or the secrets directly: locally, the key store, the terminal-only reveal and the recommended Claude Code deny rules shipped in the repository only make that harder. The [threat model](https://github.com/alnovis/urdr/blob/main/docs/threat-model.md) says where the boundary is. Names and addresses in free text are not detected, except after a personal key name such as `customerName=` or in quotes when the profile hides quoted values; in structured data they are hidden by a category on the field, or by dropping fields the profile does not allow.

## Demo

The repository includes a configuration for the [OpenTelemetry demo](https://github.com/open-telemetry/opentelemetry-demo) shop: a profile that follows one order through checkout, payment, email, accounting and fraud detection, the last two consuming from Kafka. Test scenarios recorded from the running demo, including an overloaded Kafka queue, run without it:

```sh
urd profile test --config-dir demo demo/fixtures/kafka-queue-problems
```

An excerpt from the golden report for this scenario. The handle and epoch are fixed for tests; the Rejected line lists 100 messages and is truncated after three:

```
handle: h-0000000000000001 | epoch 0000000000000000 | tokens 2
key dc7bcedc-f150-11f1-9158-020000000002 | profile astronomy-shop | source fixture | 2026-12-06 08:41:00..08:45:00 UTC | 627 messages on 2026-12-06 (fetch complete)
sanitized: hidden 507 (values of fields and JSON keys the profile does not allow; hiding does not remove messages)
notice: expanded by traceId: 103 values, 422 messages

## Checks
Latency: r1 checkout -> fraud-detection +1m 13s (max 2.0 s)
Rejected: r1 m25 duplicate order; r1 m27 duplicate order; r1 m29 duplicate order; ...

## Trace
row  received  checkout     email  accounting      fraud-detection
r1   08:41:42  -1 ms skew?  +2 ms  rejected +3 ms  +1m 13s
```

The order reached fraud detection 1 min 13 s after checkout, against a 2 s limit; accounting rejected it as a duplicate 100 times; 422 of the 627 messages came from the second fetch by trace ID.

## Getting Started

```sh
cargo install --locked urdr
claude mcp add --scope user urdr -- urd mcp
```

Release archives for Apple Silicon Macs and x86_64 Linux are on the [releases page](https://github.com/alnovis/urdr/releases). Before the first session, read [connecting an agent](https://github.com/alnovis/urdr/blob/main/docs/connecting.md): where source credentials are stored, and the recommended deny rules for Claude Code. The [documentation](https://github.com/alnovis/urdr/tree/main/docs) covers sources, profiles, the MCP contract, pseudonymization and the threat model.

urdr is written in Rust and licensed MIT or Apache-2.0.
