# Query playbook: discover, measure, retrieve

## Live contract first

Read `intelligence_schema` for supported fields and operators. Pass each example as the `query` argument to `query_intelligence`, adapting the filters to the question.

### Grain matters

| Grain | Use |
|---|---|
| domain_record | Domain-level footprint, raw federal awards, contact availability, business classification, platform presence, hiring presence |
| location | Actual place/address, labels, permits, capacity, providers, technology roles |
| listing | Provider rating/count/store/URL; potentially several ratings per listing |
| person | Published roles and their sources |
| job | Posting ID, title, employer, location, dates, status, URL |
| statement | Original extracted text, kind, number/unit, source page |
| offer | Individual item offer with amount, currency, serving, surface |
| menu_item | Name/categories/description/variants where supported; item existence or menu clues |
| business / relationship | Canonical business identity and supported typed relationships; inspect live contract |

Use `person` with `job_title` for a role and `company.domain` for the employer. Check `roles` and `sources` for attribution. A domain’s `contacts.people` flag indicates the presence of people. It cannot tell you headcount.

## Independent query patterns

Use actual requested geography and thresholds; examples are not required filters. Predicates in a `where` list are ANDed; `in` is OR within one field. Use `and`, `or` and `not` groups only where the live POST contract supports them. `having` binds all predicates in the same child group to one child row. Different child groups are separate existence checks and may refer to different places. Do not infer same-store truth across sibling groups. `include` retrieves bounded child previews without changing membership.

**Broad physical capacity first** (no cuisine label requirement):

```json
{"grain":"location","where":[{"field":"address.country","op":"in","value":["US","USA","United States","United States of America"]},{"field":"trading","op":"eq","value":"not_closed"},{"field":"seats_stated","op":"gte","value":250}],"select":["id","name","address.city","address.region","cuisines","seats.stated","capacity"],"limit":100}
```

Compare to the same query with a cuisine membership predicate; inspect empty and non-normalized labels client-side. `seats_stated` includes seat bands using the lower bound for qualification; `capacity` uses the largest exact seats or occupant load, not necessarily seats. Check individual permits.

**Federal awards for a shortlist**

Replace the example domains with a shortlist from the search. Check award totals in small groups. A nationwide award query can time out.

```json
{"grain":"domain_record","where":[{"field":"domain","op":"in","value":["example.com","example.org"]},{"field":"federal_awards.total_usd","op":"gte","value":1000000}],"select":["domain","name","location_count","federal_awards.total_usd"],"limit":100}
```

The total includes loans, grants and other payments. Check the company overview for program, award ID, recipient and address. Deduplicate awards across domains and keep financing separate from revenue.

**Provider demand** (choose ONE provider per leaderboard; do not require another provider):

```json
{"grain":"listing","where":[{"field":"provider","op":"eq","value":"opentable"},{"field":"review_count","op":"gte","value":5000}],"select":["company.domain","store","review_count","rating","reviews_stated","listing_url"],"limit":100}
```

Run independently for Uber Eats, Grubhub, Slice, ezCater and any other relevant available provider. Provider counts and ratings are not interchangeable. Retrieve all pages above the threshold; deduplicate by provider/store/listing identity, then sort numerical results locally if not sortable. A domain with Italian locations can still contain unrelated sibling listings. Do not call reviews orders or transaction counts. Check rating semantics and status, and whether the listing transferred from a predecessor.

**Hiring titles** (one short literal at a time is a useful fallback when wider queries fail):

```json
{"grain":"job","where":[{"field":"title","op":"contains","value":"director of marketing"}],"select":["company.domain","title","employer","location","date_posted","current_status","url"],"limit":100}
```

Try other independent title phrases: `director of operations`, `marketing director`, `director of catering`, `controller`, `purchasing manager`, `beverage director`, `sommelier`, `general manager`, `executive sous chef`. Do not require all. Search literal title variants separately if needed. Inspect `get_company` hiring descriptions for P&L, budgets, staffing, purchasing, openings and compensation; don't assume those nested fields are globally filterable. Date or status fields are posting-stated, not proof an opening is live.

**Actual workforce or sales statements** (read whole text and source page):

```json
{"grain":"statement","where":[{"field":"sentence","op":"contains","value":["million in annual sales","million in annual revenue","annual gross sales","million in sales"]}],"select":["company.domain","sentence","kind","number","unit","page"],"limit":100}
```

Try employee/team-member phrases, actual title strings, purchase volumes, food costs, throughput, square footage, openings and explicit event terms. The numeric field is the largest extracted number, not necessarily the employee, revenue or seat figure. Avoid a numeric prefilter if it loses useful statements; parse the sentence, date and subject. Avoid treating a trade article, quoted customer, biography of former employer or historic claim as the company's current revenue. Use `kind` and `number` only with interpretation.

**Event capacity**: use `grain=statement`, `kind eq event_venue_capacity`, a justified `number gte` threshold, and select sentence/unit/page. Read the context; don't combine room capacities or confuse standing and seated. Look for full buyouts, minimums, catering and venue-package prices.

**Typed classification route**: `grain=domain_record`, `where=[location_count gte 1, location_count lte 1, business.structure eq independent]`, `having.locations=[address.country in ..., cuisines in ..., trading eq not_closed]`. Use as ONE seed path, not the exclusive universe. For recovery remove structure, then remove cuisine, then relax known footprint where justified; do not relax the real-world hard requirement in final qualification.

**Targeted batch enrichment** (use exact previously discovered domains, not guessed domains):

```json
{"grain":"domain_record","where":[{"field":"domain","op":"in","value":["example.com","example.org"]}],"select":["domain","name","location_count","federal_awards.total_usd","contacts.summary","locations.coverage"],"include":{"locations":{"select":["name","address.street","address.city","address.region","cuisines","seats.stated","capacity"],"limit":3},"listings":{"select":["provider","review_count","store","listing_url"],"where":[{"field":"review_count","op":"gte","value":1}],"limit":12},"jobs":{"select":["title","source","date_posted"],"limit":10}},"limit":15}
```

Use small batches (e.g. 10-15 records initially) with 2-3 concurrent calls, respecting live limits. `include.complete=false` means preview incomplete: retrieve remaining child rows via supported continuation or bounded child query. Never label the preview count a total or the preview maximum an absolute maximum. For shortlisted candidates inspect complete people/hiring/overview and location details.

## Coverage, ordering and failure recovery

- To count matched rows, use `aggregate:{"metrics":["count"]}`; add `{"op":"count_distinct","field":"company.domain"}` on supported child grains. Only group/facet by supported fields. Distinguish rows, listing URLs, domains, operating companies and locations. A grouped aggregate may be incomplete; inspect completeness. Do not infer counts from returned page length.
- Follow `meta.next_cursor` using exactly the same query shape and sorts. For company section paging follow `has_more` and `next_cursor`. Track fetched page counts, actual unique IDs and completeness. Stop only at no cursor, user-defined bounded scope or documented blocker. If rankings are required, retrieve every row in the qualifying bands or explicitly label partial results.
- Use supported `order_by` only. Check which fields support sorting. For unsortable metrics, use complete threshold bands and local ranking. Unknown is not 0. Preserve the queried field's units and precision when narrowing bands: use exhaustive integer ranges only for integer-valued fields. For fractional fields, use half-open bands only if the live operators support them; otherwise use inclusive bands sharing each boundary and deduplicate by stable row identity before counting or ranking. Do not leave fractional values between bands. Record exact boundaries and scope.
- `unknown` was not supported for cuisines. Avoid guessing an operator; retrieve the broad cohort and inspect null/empty arrays. `not` only applies to marked negatable fields and does not prove real-world absence. `not_having` has coverage semantics only for explicitly supported children.
- Large multi-child global queries and some aggregate/job/menu queries returned "published read unavailable". Do not repeatedly issue the same failing scan. Retry once with smaller output, then simplify the predicate, remove expensive children, use independent bounded cohorts, and enrich exact domains. A failed query yields unknown, not zero matches. Report failed routes and scope, and use an authorized alternative when available.
- Preserve data progressively. The connector and local artifact runtime may not share state: explicitly transfer compact returned rows or a supported export into the working artifact, verify row counts, and avoid generating a spreadsheet from memory. Never claim a connector export or file write succeeded until verified.
