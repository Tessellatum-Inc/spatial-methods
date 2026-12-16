# Tessellatum: Next-Generation Architecture

**Status:** Greenfield-first architectural direction  
**Date:** 16 December 2026  
**Purpose:** Define the system Tessellatum should build toward without treating the current repository, product or service estate as a constraint.

## 1. The design question

Do not begin with: "How do we connect the applications we already have?"

Begin with:

**What infrastructure would let Tessellatum repeatedly turn important real-world questions into decisions and outcomes customers will pay for?**

The target is not a generic GIS platform, satellite-image shop, data marketplace, consultancy portal or collection of dashboards.

Tessellatum should become an independent spatial intelligence business: it discovers valuable questions, assembles the evidence needed to answer them, produces defensible spatial intelligence, delivers it in a form customers can use, and learns whether that intelligence improved the customer's economics.

The company should control the customer proposition, workflow, methods, quality, delivery and learning loop. It should remain free to use external data, models, sensors, software and specialist providers.

## 2. The core operating loop

The fundamental unit of work is not a map, image, dataset, API call or model run. It is a **decision case**.

A decision case connects:

1. **Customer and context** — who needs to decide, where, when, and under what constraints?
2. **Decision** — what action could change, and what is the cost of getting it wrong or doing nothing?
3. **Evidence requirement** — what must be observed, measured, inferred or verified?
4. **Acquisition plan** — which data, providers, permissions, methods and costs are required?
5. **Production plan** — which computations, domain models, human reviews and quality gates are needed?
6. **Finding** — what does the evidence support, what remains uncertain, and what should not be concluded?
7. **Action and delivery** — what must the customer receive or do, in what format and by when?
8. **Outcome** — what changed in revenue, cost, risk, time, asset performance or opportunity?
9. **Learning** — what should improve in the product, method, provider choice or pricing next time?

This loop should be repeatable, inspectable and increasingly automated. Human judgement remains explicit wherever evidence, permissions or consequences require it.

## 3. Proposed architecture: six connected planes

These are logical responsibilities, not six applications or six mandatory infrastructure deployments.

### A. Customer and Decision Plane

Owns the commercial relationship and the problem being solved.

Core concepts:
- Customer, organisation, stakeholder and operating context.
- Decision case, objective, geography, time horizon and constraints.
- Customer baseline, success measure and cost of inaction.
- Product offer, scope, service level, exclusions and acceptance criteria.
- Quote, order, contract, payment, entitlement, delivery and support.
- Outcome measurement, renewal and expansion.

This plane must answer: **Who is paying, for which decision, what have we promised, and how will we know it was valuable?**

Do not confuse a contact record, a product catalogue entry or a successful payment with a fulfilled customer outcome.

### B. Discovery and Acquisition Plane

Finds and secures the evidence needed for a decision.

Core concepts:
- Data-source and provider registry.
- Sensor, mission, platform, collection and product catalogues.
- Coverage, resolution, revisit, latency, history and availability.
- Access, procurement, licensing, resale, redistribution, white-label and derivative-work rights.
- Cost, delivery constraints, service terms and provider reliability.
- Open-data, customer-supplied, partner and commercial acquisition paths.
- Source substitution and fallback plans.

Rights must be represented as distinct, scoped permissions. A public download, API key or provider account does not automatically confer commercial redistribution or derivative-work rights.

The system should select sources based on decision requirements and economics, not loyalty to one provider or a desire to collect data.

### C. Spatial Production Plane

Turns source material into reproducible spatial evidence.

Core concepts:
- Ingestion, parsing, harmonisation and metadata.
- Vector, raster, network, temporal and eventually 3D data operations.
- Domain-specific processing and models.
- Versioned workflows, execution records and immutable outputs.
- Quality checks, methodological evidence, uncertainty and limitations.
- Human review, exception handling and approval.
- Packaging, APIs, reports, maps, alerts and customer-ready deliverables.

Foundry is a candidate foundation for this plane. Its contracts, capabilities, recipes, runs, artifacts and validation reports are valuable starting points. They are not the final architecture by decree. Keep the parts that prove useful; redesign or replace anything that prevents the system from meeting real product requirements.

The production plane should support more than computation. It must manage the complete path from acquired evidence to a reviewed, deliverable result.

### D. Domain Intelligence Plane

Translates spatial evidence into meaning within a customer's operating environment.

Examples:
- Transport: route structure, network coverage, accessibility, demand, service gaps, travel-time reliability, operational exposure and investment priorities.
- Agriculture: crop condition, acreage, water stress, irrigation, flood exposure, production risk and intervention priorities.
- Infrastructure: asset exposure, condition signals, construction progress, access, service continuity and capital prioritisation.

This plane owns domain semantics, indicators, models, decision rules and interpretation. It must distinguish observation from inference, inference from prediction, and prediction from recommendation.

Domain intelligence should not be buried inside generic spatial tools. It is where customer-specific knowledge and differentiated commercial value accumulate.

### E. Trust and Evidence Plane

Makes every important claim inspectable.

Every material result should be able to carry:
- Source and acquisition history.
- Rights and permitted-use evidence.
- Input versions, processing lineage and method versions.
- Validation performed, results and responsible reviewer.
- Spatial and temporal coverage.
- Positional, thematic and temporal accuracy where assessed.
- Confidence, uncertainty, known gaps and limitations.
- Version history, approvals and customer acceptance.

A process completing successfully is not proof that its result is correct. A technically valid output is not necessarily suitable for a particular decision. A recorded licence is not proof that the licence permits the intended use.

The trust plane must preserve these distinctions instead of collapsing them into a single "verified" badge.

### F. Delivery and Learning Plane

Makes intelligence usable and compounds its value.

Delivery may take the form of:
- Web applications and interactive workspaces.
- Reports, evidence packages and downloadable datasets.
- APIs, feeds, alerts and integrations.
- Recurring monitoring and exception notifications.
- Embedded or white-label products where permitted.
- Managed analytical services for complex decisions.

The learning loop measures:
- Time from question to usable answer.
- Cost to acquire and produce the evidence.
- Delivery reliability and review effort.
- Customer action taken.
- Economic or operational outcome where measurable.
- Repeat use, retention, expansion and referral.

This is how Tessellatum learns what to standardise, what to automate, what to retire and what customers will pay to receive again.

## 4. The system's central objects

The architecture should eventually share a small number of durable, linked concepts:

| Object | Meaning |
|---|---|
| Decision Case | The customer question, decision, context and success measure |
| Evidence Requirement | What must be known to support the decision |
| Source / Provider | Where evidence can come from and under what conditions |
| Acquisition | The specific access or procurement event and its rights/cost |
| Asset | An original or derived data object with version and provenance |
| Method | A documented analytical or computational approach |
| Workflow | A versioned sequence of methods, dependencies and human gates |
| Run | A specific execution with inputs, environment and results |
| Finding | An evidence-backed statement with uncertainty and limitations |
| Recommendation | A proposed action, explicitly separated from the finding |
| Deliverable | The customer-facing output and its acceptance criteria |
| Order | The commercial commitment and fulfilment state |
| Outcome | The observed result after customer use |

These are conceptual contracts, not a demand to create one giant database schema immediately. Start with the smallest set required by a paying pilot. Preserve stable identifiers and explicit relationships so the system can evolve without data duplication.

## 5. Product architecture: many decision products, shared infrastructure

Products should be organised around customer decisions, not around data formats or algorithms.

### Route Intelligence

A transport-network intelligence product, not merely a route comparison interface.

Potential decision jobs:
- Understand where a network does and does not serve people or places.
- Assess route coverage, connectivity and accessibility.
- Compare service configurations and network changes.
- Identify operational gaps, overlaps and investment priorities.
- Assess exposure to disruption and infrastructure constraints.
- Produce evidence for operators, cities, planners and funders.

RouteTool can contribute user research, routing workflows, network visualisation and existing operational knowledge. It may become a module, pilot interface or be replaced. Its current interface is not the product boundary.

### Earth Observation Intelligence

A family of decision products, not a catalogue of satellite scenes.

Potential decision jobs:
- Monitor crop development and stress.
- Identify and track land or water changes.
- Assess flood exposure and recovery.
- Monitor infrastructure and environmental conditions.
- Provide recurring evidence over customer-defined areas.

Tessellatum may broker, procure, resell where authorised, white-label where authorised, or create value-added outputs. The commercial role and rights must be checked for each offer.

### Future domains

New products should enter when there is a costly customer problem, accessible evidence, a feasible method, a deliverable path and credible economics. The platform should not dictate that every domain must be built.

## 6. The infrastructure should be provider- and engine-independent

The architecture should not depend on:
- One satellite operator or EO catalogue.
- One cloud host or database.
- One GIS engine or routing provider.
- One AI model or orchestration framework.
- One frontend framework.
- One customer-facing application.

Replaceability is a design requirement, not an excuse to build abstractions before they are needed. Introduce an adapter or common contract when there are at least two real implementations, a meaningful switching risk, or a clear product requirement.

Prefer open standards, portable formats, documented APIs and reproducible builds. Keep large source data out of Git repositories and avoid duplicating data between services without a clear reason.

## 7. A new role for the existing estate

Existing systems are candidates, not constraints.

| Existing asset | Potential contribution to the new architecture | Decision rule |
|---|---|---|
| Foundry | Spatial production, capability contracts, recipes, execution lineage and validation | Retain and evolve where it supports real production requirements; replace gaps deliberately |
| Supabase Core | Early customer, product, asset and operational records; possibly a first system of record | Keep only if security, scale, portability and domain boundaries remain sound |
| Operations | Internal control surface and workbench | Rebuild around decision cases, product readiness, commercial fulfilment and outcomes if that is more useful |
| RouteTool | Route Intelligence prototype, routing and network workflows | Productise, modularise or replace based on customer testing |
| Gazette reconstruction service | A specialised route/network evidence acquisition and reconstruction capability | Treat as a component if its output passes quality and provenance gates |
| Surface-water worker | Candidate EO processing method | Fix security, validate the method and establish a paying decision use before commercial exposure |
| Tessellatum Intelligence | Market, technology, supplier and opportunity discovery | Use it to inform product strategy and source qualification, not as the production engine |
| Public Estate | Customer acquisition, explanation and distribution | Publish only verified offers and accurate readiness claims |

Do not merge every repository or database just to create the appearance of a unified platform. Unify contracts and workflows where they create leverage; keep deployment and data boundaries separate where they reduce risk.

## 8. Security, governance and commercial controls

These are foundational, not later polish.

- Authenticate every customer and internal action according to its risk.
- Authorise by organisation, role, resource and operation—not merely by whether a user is signed in.
- Keep service credentials server-side and use least-privilege service identities.
- Treat public endpoints as hostile; Origin checks are not authentication.
- Make privileged functions narrow, audited and explicitly permissioned.
- Separate private customer data, internal commercial records and public product evidence.
- Record consent, ownership, attribution, usage rights and withdrawal terms for contributed material.
- Make payment, entitlement, procurement and fulfilment states explicit and reconcilable.
- Keep immutable evidence of what was promised, acquired, processed, reviewed and delivered.
- Design for deletion, retention, export and incident response.

No customer order should trigger expensive or irreversible third-party procurement without an approved payment, deposit or explicit commercial commitment.

## 9. Build sequence: prove the loop before building the empire

### Stage 1 — Define the decision products
Select one real buyer and one costly decision for Route Intelligence and one for EO. Write the decision case, evidence requirement, deliverable, acceptance test, price hypothesis and measurable customer outcome.

### Stage 2 — Build the minimum commercial control loop
Create only the records and workflows needed to qualify a customer, scope an offer, quote, approve procurement, fulfil delivery, record acceptance and measure outcome.

### Stage 3 — Prove one production workflow end to end
Use the cheapest lawful evidence source. Produce a result with provenance, validation, uncertainty, human review and a customer-ready deliverable. Measure actual cost and effort.

### Stage 4 — Productise what repeats
Promote repeated work into versioned methods, workflows, adapters, domain indicators and product templates. Keep one-off work out of the shared platform until reuse is demonstrated.

### Stage 5 — Automate and distribute
Automate stable steps, introduce recurring monitoring where customers value it, improve self-service delivery and publish qualified offers. Add infrastructure only when volume, reliability or customer requirements justify it.

### Stage 6 — Consolidate and retire
Review every service, repository, table, workflow and interface. Keep, refactor, merge, replace or retire based on customer value, security, cost and operational complexity. Document migrations and preserve customer obligations before removal.

## 10. Economics as an architectural constraint

The system must make unit economics visible.

For each decision product, track:
- Customer acquisition and qualification effort.
- Data access and procurement cost.
- Compute, storage, API and hosting cost.
- Analyst and quality-review time.
- Delivery, support and maintenance cost.
- Gross contribution and repeat revenue.
- Customer value created or protected.

Prefer workflows that can be delivered repeatedly with improving margins and quality. Do not buy data, build expensive infrastructure or create a broad marketplace based on imagined demand. Where third-party costs are material and non-refundable, obtain customer commitment first.

## 11. Architectural decision tests

A proposed component belongs in shared infrastructure only when it passes at least one of these tests:

1. It is reused by multiple products or customers.
2. It materially reduces delivery cost or time.
3. It improves trust, security, quality or legal compliance.
4. It creates a durable advantage in a valuable workflow.
5. It enables a product or customer commitment that cannot otherwise be fulfilled.

A component should be redesigned or retired when it duplicates another source of truth, has no active product use, creates disproportionate security or maintenance risk, or constrains a more valuable direction.

## 12. What this architecture does not assume

This direction does not assume that:
- Foundry must remain the central platform in its current form.
- Supabase must remain the permanent system of record.
- RouteTool must retain its current interface or codebase.
- All products need one shared frontend or one database.
- Every spatial workflow should run through Foundry.
- AI should make consequential decisions without review.
- Every data source can be resold or redistributed.
- A marketplace, universal spatial index or autonomous GIS agent is required for the first commercial success.

The architecture is a hypothesis to test through real customer decisions and delivery evidence.

## 13. The governing principle

**Own the decision workflow, not the dependencies.**

Tessellatum should be able to change its data suppliers, models, compute engines, cloud services and interfaces without losing the customer relationship, the evidence history, the product knowledge or the ability to deliver value.

Build only what compounds: customer trust, reusable methods, domain intelligence, delivery reliability and economic advantage.
