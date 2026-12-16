---
name: commercial-intelligence-discovery
description: Use Lumitra for sales prospecting, including comparing named restaurants as potential customers. Find, qualify and rank accounts using estimated sales, purchasing power, workforce, hiring, events and other business signals.
---

# Commercial intelligence discovery

Identify the buyer’s goal, target geography, exclusions and whether to rank locations, brands or operators. For a request like “independent Italian restaurants doing $2–5 million per location,” verify independence and cuisine, and distinguish reported sales from estimates.

1. Read `intelligence_schema` for available fields. For known businesses, use `get_company` for relevant sections with at most 100 rows per page. Follow the section cursor for more. Use the [query examples](references/query-playbook.md) to search with `query_intelligence`. When starting from saved searches, use `list_saved_searches` and apply their filters through `discover_restaurants`.
2. Choose [commercial signals](references/commercial-signals.md) relevant to the buyer. Search separately for evidence such as event capacity, customer demand and hiring. Combine the candidates and keep the evidence that surfaced each one. Requiring every signal can hide strong matches.
3. Check for [missed matches and misattributed evidence](references/recall-and-attribution.md). Repeat a promising search without incomplete labels such as cuisine or ownership. Verify candidates against their menus, websites, locations and operator records. Deduplicate at the requested level.
4. For [staffing and hiring](references/workforce-intelligence.md), distinguish a named role, a vacancy and a reported headcount. For a shortlist, filter `person` by `company.domain` and select `job_title`, `company.domain` and `sources`. Check whether the evidence applies to one restaurant or its parent group.
5. Rank by the buyer’s goal. Explain why each match fits, cite the source and date where available, and flag unresolved facts. Treat missing evidence as unknown. Give the basis for estimates. Review counts, loans and seating capacity alone cannot establish sales.

For large lists, use the [export and quality checks](references/output-and-quality.md). Keep track of pages and unique matches. Distinguish the candidates found from the ones verified and state when a ranking covers only a sample.
