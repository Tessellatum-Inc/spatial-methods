# Tessellatum: Operating Direction and System Architecture

**Status:** Working strategic direction  
**Last updated:** 16 December 2026

## North star

Tessellatum is building an independent spatial intelligence and Earth-observation (EO) products business. Its purpose is to help customers make better economic and operational decisions: increase revenue, reduce costs and inefficiencies, protect assets and capital, reduce risk and uncertainty, accelerate decisions, and unlock opportunities.

The business is not intended to become a satellite operator, a generic GIS consultancy, or a commodity imagery reseller.

**Build the capability. Own the customer. Control the workflow. Keep data sources replaceable. Sell the result.**

Independence means control of the customer proposition, methods, workflows, quality assurance, product packaging, delivery and customer relationship. It does not require owning satellites or rebuilding commodity software.

## Business architecture

Tessellatum is organised around three connected operating layers.

### 1. Product Desk — commercial operations

The Product Desk is the internal commercial system for qualifying, assembling and fulfilling EO and spatial products. Its core responsibilities include:

- Maintaining supplier and provider records.
- Defining products, specifications, applications, coverage and delivery characteristics.
- Recording data-access, procurement, distribution, resale, white-label and derivative-work permissions as distinct rights.
- Tracking costs, pricing, quotes, orders, procurement, fulfilment and delivery.
- Controlling which products may be published and sold.

A product must not be represented as orderable until its technical feasibility, permissions, costs and fulfilment path have been checked. Access to data does not automatically grant resale, redistribution, white-label or derivative-work rights.

### 2. Foundry — reusable technical production

Foundry is Tessellatum's provider-independent spatial production engine. It turns source data into validated, useful outputs through reusable capabilities, including:

- Data-source adapters and ingestion.
- EO processing and spatial data harmonisation.
- Classification, feature extraction and change detection.
- Monitoring and time-series analysis.
- Spatial modelling and reconstruction.
- Validation, quality assurance, provenance and uncertainty reporting.
- Reusable workflows, APIs, computation and orchestration.
- Packaging and delivery of outputs.

Foundry should build capabilities once and reuse them across products. Sources should remain replaceable: open data can support early development, with commercial data introduced when justified by customer requirements and permissions.

Foundry is not simply an API collection or a collection of isolated scripts. It is the reusable production layer behind multiple Tessellatum products.

### 3. Storefront — customer distribution

The Storefront is the customer-facing catalogue and transaction pathway. It should communicate:

- The decision or problem a product supports.
- Its geographic coverage and technical specifications.
- Demonstration outputs and known limitations.
- Whether it is ready to order, quotation-based or still under development.
- How customers can enquire, purchase, receive and use the output.

The Storefront must reflect actual technical and commercial readiness. It should not advertise products that Tessellatum cannot legally or operationally fulfil.

## How the layers connect

The Product Desk defines and governs the commercial product. Foundry provides the technical workflow that produces it. The Storefront presents the qualified offer and receives customer demand.

A product definition should map to a repeatable production workflow, a documented quality process, a delivery format and a commercial fulfilment path. The same Foundry capability may support several products; products should not duplicate the underlying computation.

## Initial application catalogue: agriculture

Agriculture is a practical first application area for developing and testing the product model. Candidate product families include:

1. Crop condition and crop development monitoring.
2. Crop type and acreage mapping.
3. Drought and water-stress intelligence.
4. Irrigation and agricultural water-use intelligence.
5. Agricultural flood and inundation assessment.

These are product hypotheses, not claims of current availability. Each must be qualified against a real buyer and decision, data availability, technical method, validation requirements, geographic coverage, permissions, delivery constraints and economics.

## Commercial roles and revenue logic

Tessellatum may combine three complementary roles:

- **Broker:** source and arrange access to third-party EO data or products.
- **Authorised reseller or white-label distributor:** distribute products under explicitly agreed commercial permissions.
- **Value-added provider:** combine source data with Tessellatum's own processing, methods, analysis and delivery.

Potential revenue models include procurement margins or commissions, authorised resale, value-added evidence packages, recurring monitoring, maintained spatial datasets and indicators, and technical processing or modelling. The objective is to develop repeatable customer value and repeat purchasing where demand supports it, rather than depend only on one-off imagery sales.

The commercial test for every offer is whether it improves a customer's economics or decision-making in a measurable way.

## Relationship to other Tessellatum components

- **Tessellatum Intelligence:** research and editorial intelligence about the EO and spatial industry. It informs market understanding and product decisions; it does not replace the Product Desk.
- **Tessellatum Foundry:** reusable technical production capabilities.
- **Tessellatum Product Desk:** internal commercial product and fulfilment operations.
- **Tessellatum Storefront:** customer-facing distribution.
- **RouteTool:** a spatial product and potential consumer of Foundry capabilities, not Foundry itself.
- **Tessellatum Operations:** the broader private operating environment for commitments, opportunities, relationships and execution.

These components should share capabilities and interfaces rather than become disconnected applications that duplicate data, workflows or computation.

## Execution sequence

1. Audit the existing technical estate: Foundry repository, deployed services, RouteTool and existing spatial methods. Record what works, what has been tested, what remains unverified and what can be reused.
2. Establish the Product Desk data model for providers, products, capabilities, permissions, costs, quotes and orders.
3. Qualify a small initial provider and product whitelist. Verify technical capability and commercial permissions rather than assuming them.
4. Define the first agriculture product specifications and map each to a feasible, testable Foundry workflow.
5. Connect product definitions to repeatable production, quality assurance, procurement and delivery.
6. Implement costing, pricing, quoting, approvals, fulfilment and order tracking.
7. Publish only qualified offers through the Storefront.
8. Validate with paying customers. Track customer outcomes, delivery cost, margin, fulfilment effort and repeat demand before expanding.

## Operating constraints and safeguards

- Prefer open data, open-source tools and existing infrastructure where they meet the requirement.
- Avoid speculative imagery purchases, large data archives, unnecessary subscriptions and expensive infrastructure before demand is demonstrated.
- Use customer deposits or explicit customer approval to cover significant non-refundable third-party data costs.
- Consolidate deployments and avoid unnecessary rebuilds.
- Preserve working production services and billing flows unless a change is deliberately approved.
- A healthy deployment is not proof of technical integration or commercial validation.
- Distinguish clearly between completed, tested, unverified and proposed capabilities.
- Do not make customer-facing promises until technical readiness, permissions and fulfilment have been checked.

## Decision rule

Prioritise work that creates reusable capability, improves a customer's economics, strengthens Tessellatum's control of its customer relationship or delivery workflow, or produces evidence of paying demand. Avoid building disconnected infrastructure or expanding a catalogue simply to appear larger.

---

**Repository boundary:** This document is a public-safe statement of Tessellatum's direction and architecture. Keep confidential supplier terms, customer records, prospect pipelines, negotiated prices, private margins, credentials and transaction details in private systems.