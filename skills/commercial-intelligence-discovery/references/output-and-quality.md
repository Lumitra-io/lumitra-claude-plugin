# Deliverables, evidence ledger and quality control

## Default result

Give the commercial answer and the strongest examples first. For a large list, produce an XLSX/CSV or requested format with a single primary prospect table that can be sorted and filtered. Avoid exploding the same candidates into many overlapping categories. Add only useful supporting tables: per-signal rankings, unresolved/excluded records, evidence/provenance and methods/coverage. Use the appropriate artifact skill for creating and checking the file. Keep private/internal data out of public exports unless specifically authorized.

Use one row per actual target unit. For venue-level discovery, a canonical business alone is not enough: retain location ID or normalized full address, and domain for lookup. For company-level discovery use a canonical business/operator key; do not count venue rows as companies. Track aliases and deduplication decisions. Keep rows with uncertain eligibility separate or explicitly marked candidate, never hide them among verified matches.

Suggested columns (adapt to actual objective; blanks mean unknown, not zero):

| Column group | Fields |
|---|---|
| Identity | Rank/tier, prospect ID, business/brand, physical location/address/city/region/country, domain, operator/legal entity, group, known locations, verified footprint and independence status |
| Fit | Why relevant, discovery paths, match/uncertainty/conflict, source scope, validation status |
| Financial | Actual reported revenue and period/source; raw federal total; deduplicated loans/PPP/RRF/grants separately; conditional estimate with assumptions if justified |
| Capacity and demand | Seats or band, occupant load separately, event capacity type, distinct provider counts and URLs, review snapshot date |
| People and hiring | Stored people count, verified named current role holders/functions, specific titles, stored and attributed posting counts, board count, currentness, workforce disclosures, compensation context |
| Other evidence | Technology with role/observed status, menu/price evidence, catering/event offers, opening/growth facts, relevant sources |
| Provenance | Lumitra record link; exact external source URL, fact ID or locator; observed/source dates; direct/derived/inferred/unknown/conflicted; remaining checks |

Evidence rows: prospect ID, entity/venue scope, discovery path, metric, raw value, normalized value/unit, evidence status, source URL, locator/ID, source date, observed date, attribution notes and confidence. Preserve every material source, not only a generic domain link. If multiple evidence rows support a result, link to the evidence table. Cite stored facts as stored; label independently verified external facts accordingly. Report no direct data for unknown cases.

## Count reconciliation

For each route, record the exact query, threshold/units, geography and predicates, aggregate matched rows/distinct count if available, fetched rows, pages, completion/cursor, errors, recovered unknowns and accepted candidates. Count unique units separately from observations, ratings, permits, job posts or people. State union overlap and deduplication. Include explicit coverage for in-depth checks (e.g. 21/200 people sections, 18/200 award audits); do not represent a preliminary shortlist as fully verified. Reconcile screened = retained + excluded + unresolved if those are disjoint; document other categories if used.

The primary list must have the requested count if enough defensible candidates exist. If not, give the actual count and blocker plus separate review candidates. For a ranking by a specific metric, exhaust the cohort/band or disclose that it is a partial ranking. Never use an aggregate count as the number researched. If source timeouts or limits block coverage, document attempted fallback and what was not verified; do not claim future completion. Preserve a durable checkpoint for long work and continue when asked using the saved ledger rather than redoing completed rows.

## Completion review

Check the strongest candidates against raw sources and inspect representative candidates with weaker/missing fields to prevent coverage bias. Investigate material attribution conflicts before calling them verified. Do not promote a weak lead merely to reach an arbitrary count. For a new ranking or discovery approach, report why it worked, what it missed and next meaningful improvements. For prospecting, keep the user-facing list useful for decision-making; avoid an exhaustive technical handoff unless requested.
