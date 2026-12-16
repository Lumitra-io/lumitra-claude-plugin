# Recall recovery and evidence attribution

## Classification recovery

Run a baseline with the intended exact filters and record count, then remove suspect filters individually. Example: compare exact Italian labels to every U.S. venue with 250+ stated seats. Inspect empty/null cuisines, compound strings ("Italian, Seafood"), synonyms ("Italian Cuisine"), descriptive prose, and misleading values ("American" for an Italian-named venue). Broad substring matching is only a candidate generator: a mixed-cuisine steakhouse, city name, ingredient or prose about a neighboring venue is not proof. Check official self-description, actual menu, relevant provider categories and permit DBA. An alternative cuisine label or name should not automatically override conflicting evidence; record why it is relevant. Pizza-only places may be appropriate for a broad Italian request but separate them if the goal is full-service dining.

Repeat the pattern for independence, location count, business type/segment, technology and other imperfect classifications. Recover candidates from name/domain, menu themes, price, raw awards, listing store, event statements, job employers and legal entities. Do not require every candidate to have labels in multiple fields. For bounded cohorts, inspect all records; distinguish a full recovery pass from a sample or name regex. Compare sets by stable unit and deduplicate overlaps. Quantify missing fields and recovered candidates; report false positives as well as successes. No supported unknown operator? Fetch a bounded broader cohort and inspect the actual field. An unavailable query is not a zero-match result.

## Identity and operating scope

Build a small entity graph for each serious candidate:

- Canonical company/domain and aliases; accepted physical location IDs/address/unit/city; current operating state; official location page.
- Venue brand/DBA; actual operating legal entity and license numbers; group/parent, franchise relationship, sister concepts, management company, shared properties and ownership where relevant.
- For each commercial fact, the entity/location actually named by the source, not just the record storing the fact.

A domain with one known location can represent a group, a venue of a multi-concept group, a franchisee with other locations or a partially collected chain. A company may have multiple domains for one location. The same address may host separate venues; same phone, license or name alone does not always establish identity. Check official site, related brands and public authority sources where allowed. Do not infer ownership just from a service provider, shared hotel or shared address. Preserve both brand footprint and operator footprint. If the user wants solo independents, exclude confirmed chain/group/franchise cases at the requested operator scope and keep unresolved cases in a separate candidate queue. If the user instead wants solo brands within larger operators, retain them and label parent scope.

Use clear status values:
- `verified_independent_single_site`: positive evidence of one site and independent operator, no material unresolved contradiction after the stated checks.
- `candidate_single_site`: one known site or plausible local operator, but full independence/footprint unverified.
- `group_or_multi_site`: evidence establishes affiliation or multiple sites inconsistent with a solo-operator requirement.
- `unresolved` / `excluded`: insufficient or conflicting identity; wrong business, cuisine, geography, scope or closure.

Do not silently label a preliminary classification as verified. Negative search results are not conclusive proof of no parent; document checks and residual uncertainty.

## Attribution pitfalls to test

| Evidence | Validate |
|---|---|
| License and seats | Permit number, current status, correct DBA/operator, address/unit, separate ballroom/employee cafeteria/food hall/adjacent site; exact seats vs band or occupant load. |
| Federal award | Unique award ID, actual recipient and legal address, program and date; same award on multiple domains; grants vs loans; parent-level awards and historical operator. |
| Provider listing | Actual store name/address, platform-specific listing identity, transferred reviews, sibling non-target listings; multiple rating rows per listing. |
| Job posting | Actual employer, board, unique requisition, location/date; shared operator boards and external recruiters. |
| People | Source role/organization, actual operating relationship, dates, deduplication; register agent, outside guest, media author, former staff. |
| Website statements | Complete quote, subject, date, unit; marketing copy, guest counts, historical bios or customer case studies. |
| Menu offer | Store applicability, portion, currency, menu/offer surface, channel; repeated item/variant. |

Use observed, derived, inferred, unknown and contradicted as evidence statuses; preserve raw and interpreted values. If evidence is material to ranking, resolve it or downgrade confidence. When the user asks what Lumitra knows, separate newly retrieved external facts from stored ones. When the user asks for the best prospect rather than a corpus-only report, consult first-party sources or authority/provider pages when authorized to fill decisive gaps; cite where the new facts came from. Do not invent access to unavailable sources.
