---
status: emergent
scope: company
description: "Learnings and rejected patches for scout"
last-reviewed: 2026-11-22
tags: [skills, memory, learning]
related: []
---

# scout, memory

Third leg of the skill folder. Read at stop 0 of every run, written only on one of the three triggers: an operator correction, a STOP record, or a lesson the skill did not carry before. A run that produces none of them writes nothing.

## Tool ledger

Which tool answered which kind of page, and what failed to render. Read at stop 0 and written at stop 5, so a run does not rediscover it.

| Date | Variant | Page kind | Tool that answered | Failed renders |
|---|---|---|---|---|
| 2026-11-25 | company | site and blog pages, server-rendered, the developer docs | Exa fetch, several URLs per call | none |
| 2026-11-25 | company | navigation and link map, FAQ accordions, the pricing slider | Playwright | none |
| 2026-11-25 | company | LinkedIn, founders, press, payment registers | Exa search | none; Firecrawl not called |
| 2026-11-25 | company | merchant help center, the store directory | Exa fetch | merchant-help.scalapay.com empty, help.scalapay.com sellers category not found, the directory list empty |
| 2026-11-25 | competitors | the field in four clusters | Exa search highlights, 5 calls, no fetch | none |
| 2026-11-25 | competitors | Alma and PayPal pricing pages, the Klarna price annex PDF, product pages | Exa fetch, several URLs per call | Alma's pricing page exposed 2x and 15 days only; the 3x and 4x rates came from run one's search highlight |
| 2026-11-25 | competitors | Klarna's Italian business pages | Exa search highlights | klarna.com/it/business and its pricing page not found, the Italian payment options page titles only; Playwright not tried |
| 2026-11-25 | competitors | reviews, comparisons, funding, the alternatives, Klarna's company facts | Exa search | heylight.com/it not found |
| 2026-11-25 | voice | the brand pages of universe.scalapay.com, the home and merchant page stylesheets, computed fonts, blog list | Playwright, one call per page, the stylesheet fetched from inside the page and the hex values counted | the English address of Brand Elements returned 404, the home never reached networkidle in 30 seconds and read on domcontentloaded plus a 7 second wait |
| 2026-11-25 | voice | the palette and typeface of the brand site | curl on the image and zip links the page listed, the images read as images | the Brand Book is a Google Drive file, not opened; the .ai palette files not parsed |
| 2026-11-25 | voice | the scraper's branding format on the home and the merchant page | Firecrawl scrape, formats branding | none; its colours matched the stylesheet counts, its framework label (bootstrap) did not match the HubSpot page |
| 2026-11-25 | voice | LinkedIn company posts, founders' posts, blog list, case studies, reports | Exa search, one call per question, post text returned in the highlights | LinkedIn pages are not fetched; the company page feed is the search tool's list and its completeness is unverified |

## Learnings

_(empty)_

## Rejected patches

_(empty)_

## STOP records

_(empty)_
