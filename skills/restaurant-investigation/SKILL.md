---
name: restaurant-investigation
description: Look up a restaurant, dish, menu price or location in Lumitra, check sources, explore saved searches or report a correction.
---

# Restaurant investigation

Use Lumitra's connected restaurant intelligence tools for published evidence. Identify the target level before searching. A company can operate multiple brands or locations, a venue can have several names, and a menu observation can belong to one location or a particular menu surface.

- Use `intelligence_schema` before composing an unfamiliar `query_intelligence` request. Use the documented POST query object, supported grains, field names, operators, conditions, sorting and limits. Place it directly inside the tool's `query` argument. Prefer narrow projections and one relevant page at a time.
- For a specific dish, query `menu_item` by `name` and, when known, `record.domain`. The `offers.amounts` field uses minor currency units. Match the returned source to the restaurant’s menu for a citation.
- Use `directory_schema` for available Directory filters. Directory results exclude accounts already held by the workspace by default. Include them with `["exclude_held", "false"]` when the question covers existing accounts. Send `discover_restaurants` the documented filters as ordered `[key, value]` pairs. Preserve repeated keys. Carry forward the same filters when paging and change only the page filter.
- Use `get_profile` to identify the connected workspace and `list_saved_searches` to read its saved Directory searches and filters.
- Use `get_company` for a known domain. Read the section that answers the question. Supported sections are `overview`, `identity`, `menu`, `people`, `hiring`, `locations`, and `locations/candidates`. Use at most 100 rows per section and follow its own cursor. Treat candidates as unresolved.
- Use `list_locations` for published locations by company domain, text, geography or provider. For a single restaurant, start with a small page such as `limit: 2`. Use `get_location` with a returned location UUID when the answer depends on one place, its identifiers or evidence.

Make the scope of the answer match the requested question. Ask for a city, address or website when different businesses match and the distinction affects the answer. For follow-ups, carry forward resolved company domains, location IDs, filters and source context. Reset a cursor when filters change and restart a collection that has changed. Keep partial samples and complete counts distinct. Only claim exhaustiveness when the tool's coverage and pagination support it.

Cite witness and publisher URLs returned by the tools. Use a Lumitra published page link when it is the available reference and describe what its evidence establishes. Include observation or confirmation dates and coverage when reported. State which location or menu surface supports a dish or price. Treat stored menu evidence as an observation that may change. Treat a missing record, missing evidence or incomplete coverage as unknown. Separate source statements from inference. Never assume that a listing establishes current availability, that a chain-wide claim follows from one venue, or that a missing result establishes absence.

If a tool reports an unsupported field or filter, read the schema and simplify the request. If a published record is missing, try a bounded search by another known name or location. If the connection requires a workspace, ask the user to reconnect through an authorized workspace.

## Report a data issue

For a requested correction or data issue, send a `reports` array through `submit_intelligence_feedback` to the Lumitra team. For a person correction or withdrawal, read the people section of `get_company` for the owning domain. Pass the canonical person ID and `person_revision` from that record. For an addition, include the person’s name. Provide the public source, supporting text and research details requested by the tool. Report the returned receipt and review status or the reason a report was refused. Use `get_feedback_receipts` when the user asks for the status later.
