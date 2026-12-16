# Workforce, hiring and organizational sophistication

Treat organizational complexity as a discovery path independent of seats, awards, cuisine and provider presence. Use three distinct objects: a named person's documented role, a posted vacancy, and a business's stated workforce. They do not substitute for one another. A company with no stored people may employ hundreds; a business with many stored names may simply have a richer website or register exposure.

## 1. Start with meaningful functions, not just executive titles

| Function | Example titles | Commercial inference to test |
|---|---|---|
| Leadership and operations | Managing partner, Director of Operations, GM, Assistant GM, district/area manager | Management layers, multi-unit scope, operating budgets |
| Marketing and brand | Marketing Director, Brand Manager, Guest Services & Communications Manager | Dedicated marketing resources, customer acquisition |
| Events and catering | Director of Events, Private Dining Director, Catering Sales Manager, Banquet Manager | Established event sales, contracts and off-premise business |
| Finance | Controller, Senior Accountant, CFO, finance director | Financial processes and spending complexity |
| Purchasing and supply | Purchasing Director, Purchasing Sous Chef, inventory/warehouse manager | Procurement decisions and inventory management |
| Beverage | Beverage Director, Wine Director, Head Sommelier, Bar Director | Beverage selection, training, purchasing and program sophistication |
| Culinary | Executive Chef, Executive Sous Chef, Chef de Cuisine, Pastry Chef, culinary director | Kitchen management, labor and specialized production |
| People and facilities | HR Director, Talent Acquisition, Training Director, Facilities Manager | Workforce complexity and infrastructure |
| Technology and growth | IT Director, systems manager, development director, franchise operations | Purchasing intent, new units or multi-site systems |

Search synonyms, combined titles, spelling variants, and function-specific responsibilities. A hands-on owner who also holds a marketing title does not automatically indicate a separate department. Many managers report to the group, not the individual restaurant. A single specialized role can be a stronger signal than twenty undifferentiated names. Keep the actual role evidence and scope, not a title-only invented organization chart.

## 2. Search and read the actual records

- Search the `person` grain by `job_title` for people and the `job` grain by `title` for vacancies. Check the role, company and dates against the underlying sources. Use `get_company` for people and hiring details.
- For each serious candidate, read every people/hiring page needed for the requested coverage, not merely `contacts.people`, first-page length or five preview titles. Save the raw entries and their source context. A count of postings/people is meaningful only when the scope and completeness are known. Track `persisted_count`, returned rows, pagination, canonical IDs, and validated counts separately.
- Inspect named person fields, job title variants, source/evidence, organization, location, roles, role status, current/historical dates, and whether the source is first-party, authority/register, third-party or external biography. A register officer/agent may be a different kind of person from an employee; do not treat a registered agent as a manager. Exclude press authors, featured chefs, award names, suppliers, guests and former staff from current operating-team counts unless evidence independently proves the relationship.
- Deduplicate stable person IDs AND investigate likely aliases, abbreviated names, repeated role assertions, and namesakes. Never merge based on name alone where people may differ. Separate verified roles by business/venue and distinct named individuals. Attribute parent managers to operator, not every venue. Count functions represented only once unless the distinction is meaningful; note a role holder serving multiple functions. Do not interpret absence of one function as nonexistence.

## 3. Job volume and compensation

Count unique requisitions by provider + board + posting identifier or stable URL; reconcile the same opening mirrored on different sites, reused IDs, multiple locations and evergreen ads. Deduplicate by role/location/employer/time when credible, preserving source variants. Compare stored rows, deduplicated rows, board-reported openings, postings actually read and board coverage. A posting may represent multiple vacancies or no longer be open. Verify posted, expiry, last-confirmed and withdrawn state where available. No expiry is unknown, not proof of active hiring. Report current verification separately. A job board capped at 10 or a preview capped at 20 is not the total workforce or even the full job count.

Check employer name, job location, description and board ownership. A shared career board can mix restaurant brands, parent, sibling or third-party recruiters. Deduplicate the same posting across domains for the same employer. Keep group-board counts separate from venue counts. Do not divide group vacancies by location count and attribute an average to an actual venue.

Use salary only as published, with currency and unit (hourly, annual, tipped, base, bonus). Look for obviously inconsistent normalization (e.g. min 60 vs max 70000 without a stated unit); inspect source text, do not silently fix or annualize. Never infer total payroll from the advertised salaries of a few openings.

## 4. Mine job descriptions for harder commercial evidence

Read the actual descriptions for high-value openings. Look for explicit annual P&L/sales responsibility, team size, number of stores, supervisory layers, annual event sales, budgets, procurement volume, supplier negotiation, technology implementation, new openings, warehouse/commissary responsibilities, operating hours and reporting lines. Preserve literal phrase, metric/unit, time period, entity/venue scope, source URL and job date. Treat requirements such as "experience managing $5M volume" as a desired applicant background, not the employer's actual revenue unless context directly states it. A title alone may not identify the budget owner or purchasing decision rights.

Search first-party statements for explicit employee counts too; read the surrounding text and subject. Extract the employee number from the sentence, not blindly from a generic largest-number field. Check whether it describes headcount, FTEs, jobs created, customer employees, a past employer, event attendees or an entire franchise system. Label time period and actual vs planned. If applicable, use lawful official sources such as employer filings or program disclosures with verified scope.

## 5. Useful outputs

For each prospect, where available, record:
- Stored people rows; validated unique current people; count of validated functions; evidence-backed titles/names and scope.
- Stored posting rows; unique attributed jobs; board-reported openings; posting date window; count and status coverage; specialized job title/compensation/description evidence.
- Direct workforce disclosure (number/range, date, scope, source); not a derived count of published profiles.
- Why the personnel evidence is commercially relevant, missing functions unknown, conflicts, role attribution and any historical or third-party records excluded.

For large target lists, read all relevant people records if the user asks for a staffing-ranked or staffing-verified list; otherwise prioritize reads according to the objective and disclose number read. Do not rank candidates by people counts if the majority have not been read. A strong direct disclosure or a dedicated procurement/marketing function can independently rescue a candidate excluded by a financial or cuisine route.
